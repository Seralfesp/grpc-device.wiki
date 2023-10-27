# NI gRPC Device Getting Started Guide

## Table of Contents

- [NI gRPC Device Getting Started Guide](#ni-grpc-device-getting-started-guide)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
    - [gRPC and Protocol Buffers](#grpc-and-protocol-buffers)
    - [Services](#services)
  - [Proto Files](#proto-files)
    - [Service Definitions](#service-definitions)
    - [Package Specifier](#package-specifier)
    - [Import Statements](#import-statements)
    - [Message Definitions](#message-definitions)
      - [Fields](#fields)
      - [Nested Messages](#nested-messages)
    - [The Session Message](#the-session-message)
  - [Driver Services](#driver-services)
    - [Mapping to the C API](#mapping-to-the-c-api)
  - [Session Names](#session-names)
  - [Migrating existing code modules to gRPC in Python](#migrating-existing-code-modules-to-grpc-in-python)
    - [Setting up your gRPC client](#setting-up-your-grpc-client)
    - [Modifying an existing example](#modifying-an-existing-example)

## Introduction

The guide will use the following learning objectives to clearly define what the learner should know:

- **High-level Learning Objective** – Create gRPC client with equivalent functionality of existing code module in the same language as existing code module.
  - **Prerequisite Learning Objectives:**
    - Create codebase in client language – Learners should be familiar with the programming language they hope to develop in.
      - Understanding of code development environments/tools.
      - Apply coding strategies to source language.
  - **Learning Objectives:**
    - **Pre-Development** – Learning objectives that pertain to actions that need to happen before development:
      - Understand gRPC limitations (supported drivers, supported client languages).
      - Identify function calls and types in source code modules.
      - Identify supporting files and their usage in gRPC example code.
      - Identify equivalent gRPC calls and types for source code module.
      - Apply reference resource for understanding gRPC calls and types (C API).
      - Create a local repository from [grpc-device](https://github.com/ni/grpc-device) for examples and documentation.
      - Apply steps to bring up a gRPC development environment in client language.
      - Evaluate feasibility of conversion to gRPC.
    - **Development:**
      - Create necessary supporting files for client language.
      - Remember useful strategies for migrating source code modules to gRPC-clients.
      - Create equivalent call in gRPC client.
      - Create grpc-client codebase with equivalent functionality.

The guide will cover the **Pre-Development Learning Objectives**. When a section corresponds to a learning objective, it will be called either at the beginning of the section and/or a reminder will be available at the end (of either a whole section or a specific paragraph corresponding to the learning objective) as well. The learner can use these learning objectives as milestones to check on whether they absorbed the knowledge or not.

The purpose of this guide is to provide a path for gRPC adoption, and allow the use of [supported NI hardware driver APIs](https://github.com/ni/grpc-device/wiki/C-API-Documentation) in the same, [supported programming language](https://grpc.io/docs/languages/) as existing code modules with a gRPC client of equivalent functionality. This guide will assume that the learner is familiar with the programming language they hope to develop in.

**Learning objective**: Understand gRPC limitations (supported drivers, supported client languages).

Since most of the [`grpc-device`](https://github.com/ni/grpc-device) APIs mirror NI's existing [C driver API](https://github.com/ni/grpc-device/wiki/C-API-Documentation), some understanding of C would be required to understand how the API works. This guide will also help in explaining how to modify an already existing example, use it as a baseline and tailor it to your application needs, lessening the impact of not having expertise in C.

### gRPC and Protocol Buffers

[gRPC](https://grpc.io/) is an open source remote procedure call (RPC) framework built and maintained by Google. The framework internally uses Google's [Protocol Buffers](https://protobuf.dev/) to structure and serialize data into messages that are sent between a client and a server during the course of a RPC. If you're starting to worry this might get complicated, don't. A deep understanding of these technologies isn't required to be successful here. However, it is important to know that the topics we'll discuss carry a dependency on gRPC, so there are still a few important pieces we need to cover.

### Services

gRPC is rooted in services. Services are entities which perform some action on our behalf and return a result. We typically don't know or care how the result is obtained, just that the service returns it to us in a reasonable time.

Think of going to a restaurant and ordering a glass of water. The waiter or waitress serving the request provides a beverage service that includes ordering water. How they obtain it typically isn't your concern. All you care about is that you ordered a drink and expect to receive it in a timely manner. Your request may also include a few parameters, such as the size, the amount of ice, and an option to include a garnish.

Whether you decide to use them or not, the waiter likely provides other services too, such as a food service or a bottle service.

The conclusion to draw from this analogy is that a server (the waiter) is capable of providing multiple services, each with its own set of actions. Those actions in turn have their own sets of input and output parameters.

## Proto Files

**Learning objectives for this section**:

- Identify function calls and types in source code modules.
- Identify supporting files and their usage in gRPC example code.

At the heart of gRPC is the [.proto](https://protobuf.dev/programming-guides/proto3/) file. These files define services, methods, and messages using the Protocol Buffer syntax. Their primary purpose is for generating [interface code and stubs](https://protobuf.dev/programming-guides/proto3/#services), but we won't be generating any source code here. Our primary use for them will be as a reference since they house all of the information required for properly invoking a RPC.

Here is a subset of the [nirfsa.proto](https://github.com/ni/grpc-device/blob/main/generated/nirfsa/nirfsa.proto) file in the [`grpc-device`](https://github.com/ni/grpc-device) project. We will reference it several times in the following sections.

```proto
package nirfsa_grpc;

import "nidevice.proto";
import "session.proto";

service NiRFSA {
  rpc Init(InitRequest) returns (InitResponse);
}
```

Note: Several lines from the original file have been intentionally omitted for simplicity.

### Service Definitions

Skipping the first few lines for a moment, we can see that a [service](https://developers.google.com/protocol-buffers/docs/proto#services) named `NiRFSA` is defined.  The service in turn defines a single method called `Init` (wrapped in curly braces) which accepts an `InitRequest` and returns an `InitResponse`.  These are message types and their definitions are further down in the file.  We will cover message definitions soon.  For now, let's examine what the other lines are doing too.  

### Package Specifier

The [`package`](https://developers.google.com/protocol-buffers/docs/proto3#packages) specifier creates a namespace for all definitions in the `.proto` file.  Namespace elements are accessed via dot notation.  Therefore, the full name of the service defined above is `nirfsa_grpc.NiRFSA` and the full name of the method is `nirfsa_grpc.NiRFSA.Init`.  This helps prevent name collisions when importing other `.proto` files.

### Import Statements

The [`import`](https://developers.google.com/protocol-buffers/docs/proto3#importing_definitions) statement allows definitions from other `.proto` files to be referenced by the current file.  Imports allow shared components to be placed in their own `.proto` files rather than requiring redefinition wherever they are needed.  All of the NI instrument driver services carry a dependency on [`session.proto`](https://github.com/ni/grpc-device/blob/main/source/protobuf/session.proto).  More on this dependency will be covered later in the [The Session Message](#the-session-message) section.

### Message Definitions

Further down the `.proto` file we will find the definitions for the `InitRequest` and `InitResponse` messages.

```protobuf
message InitRequest {
  string session_name = 1;
  string resource_name = 2;
  bool id_query = 3;
  bool reset = 4;
}

message InitResponse {
  int32 status = 1;
  nidevice_grpc.Session vi = 2;
  string error_message = 3;
}
```

#### Fields

Each [message](https://developers.google.com/protocol-buffers/docs/proto#simple) defines a set of fields (wrapped in curly braces) and each field has a name, a [datatype](https://developers.google.com/protocol-buffers/docs/proto3#specifying_field_types), and a [unique number](https://developers.google.com/protocol-buffers/docs/proto3#assigning_field_numbers).  The unique number is a low level implementation detail that can be safely ignored for our purposes.  In this case, the `resource_name` field of the `InitRequest` message is a `string`.

#### Nested Messages

Protocol Buffers also support [nested messages](https://developers.google.com/protocol-buffers/docs/proto3#nested).  Notice the `InitResponse` message's `vi` field is a `nidevice_grpc.Session` message type.  This type is defined in `session.proto` and was imported via the `import "session.proto"` statement discussed [earlier](#import-statements).

### The Session Message

NI's instrument drivers require sessions to identify resources and manage memory.  Sessions are the mechanism that allows the same driver software to communicate with multiple devices simultaneously.  Most if not all methods will require a session to identify which resource (or set of resources) an action should be performed on.  Sessions are encapsulated into their own message type to provide consistency across drivers and to enable a common set of [utilities](https://github.com/ni/grpc-device/wiki/Session-Utilities-API-Reference).  Here is the `Session` message definition from the [`session.proto`](https://github.com/ni/grpc-device/blob/main/source/protobuf/session.proto) file.

```protobuf
message Session {
  oneof session {
    string name = 1;
    uint32 id = 2;
  }
}
```

The [`oneof`](https://developers.google.com/protocol-buffers/docs/proto3#oneof) field named `session` specifies that at most one of the enclosing types can be used.  For the `Session` message above, the `session` field can either contain the name of the session as a `string` or the ID of the session as an `uint32`.  As we saw [previously](#message-definitions), the `InitResponse` message returns a nested `Session` message in its `vi` field.  The value of this field can be used by subsequent RPCs to control the initialized device.

The semantics of using either the `name` or `id` fields will be covered later in the [Session Names](#session-names) section.

**Learning objectives**:

- Identify function calls and types in source code modules.
- Identify supporting files and their usage in gRPC example code.

## Driver Services

Every instrument driver available in NI's Device Server is exposed as a separate service.  As we've [already seen](#proto-files), NI-RFSA is defined in the `nirfsa_grpc.NiRFSA` service.  Other drivers, like NI-RFSG and NI-DAQmx, are defined in the [`nirfsg_grpc.NiRFSG`](https://github.com/ni/grpc-device/blob/main/generated/nirfsg/nirfsg.proto) and [`nidaqmx_grpc.NiDAQmx`](https://github.com/ni/grpc-device/blob/main/generated/nidaqmx/nidaqmx.proto) services respectively.  For a full list of supported drivers, see the table [here](https://github.com/ni/grpc-device#supported-ni-drivers).

### Mapping to the C API

**Learning objectives for this section**:

- Identify equivalent gRPC calls and types for source code module.
- Apply reference resource for understanding gRPC calls and types (C API).

Every driver service is derived from the driver's C API.  The [Converting C API Calls to gRPC](https://github.com/ni/grpc-device/wiki/Creating-a-gRPC-Client#converting-c-api-calls-to-grpc) topic in the [`grpc-device`](https://github.com/ni/grpc-device) wiki covers mapping the driver C functions to gRPC service methods in great detail. For example, let's examine the [C prototype](https://www.ni.com/docs/en-US/bundle/ni-rfsa-20.7-c-api-ref/page/rfsacref/cvinirfsa_init.html) of the `NiRFSA.Init` method next to the `nirfsa.proto` definitions. Here are the important points:

1. Every C function call has a corresponding service method.

   <table>
   <tr>
   <th>C function call</th>
   <th>Equivalent service method</th>
   </tr>
   <tr>
   <td>

   ```C
   ViStatus niRFSA_init(
      ViRsrc resourceName,
      ViBoolean IDQuery,
      ViBoolean reset,
      ViSession* vi);
   ```

   </td>
   <td>

   ```protobuf
   service NiRFSA {
     rpc Init(InitRequest) returns (InitResponse);
   }
   ```

   </table>

2. Every method accepts a `{FUNCTION_NAME}Request` message that encapsulates the function's input parameters:
   <!---
   ```protobuf
   message InitRequest {
     string session_name = 1;
     string resource_name = 2;
     bool id_query = 3;
     bool reset = 4;
   }
   ```
   -->
   ![C_vs_request](Images/C_vs_request.png)

3. Every method returns a `{FUNCTION_NAME}Response` message that encapsulates the function's output parameters:
   <!---
   ```protobuf
   message InitResponse {
     int32 status = 1;
     nidevice_grpc.Session vi = 2;
     string error_message = 3;
   }
   ```
   -->
   ![C_vs_response](Images/C_vs_response.png)
  
4. Constants have been grouped into [Enumerations](https://developers.google.com/protocol-buffers/docs/proto#enum). For example, the equivalent of the [`NIRFSA_ATTR_ACQUISITION_TYPE`](https://www.ni.com/docs/en-US/bundle/ni-rfsa-c-api-ref/page/rfsacref/nirfsa_attr_acquisition_type.html) attribute in the `nirfsa.proto` file would be:

   ```protobuf
   enum AcquisitionType {
     ACQUISITION_TYPE_UNSPECIFIED = 0;
     ACQUISITION_TYPE_IQ = 100;
     ACQUISITION_TYPE_SPECTRUM = 101;
   }
   ```

Note: As mentioned in the [General API Differences](https://github.com/ni/grpc-device/wiki/General-API-Differences) wiki:

   > Some parameters have different names and values than in the C API. To find the name, go to the proto file, search for the function. There, you will find the mapped request message. The proto file also contains the message structure, with the parameter names, and the possible parameter values.

   For example, RFSA's `Acquisition Type` attribute is called [`NIRFSA_ATTR_ACQUISITION_TYPE`](https://www.ni.com/docs/en-US/bundle/ni-rfsa-c-api-ref/page/rfsacref/nirfsa_attr_acquisition_type.html) in the C API. In gRPC, the attribute is called `NIRFSA_ATTRIBUTE_ACQUISITION_TYPE` instead.

   ![C_vs_grpc_attr](Images/C_vs_grpc_attr.png)

As we expect, each input parameter is defined as a field in the `InitRequest` message and each output parameter is defined as a field in the `InitResponse` message.  The parameter names have changed slightly to meet the `proto3` style guidelines, but their semantics haven't.

Now for the bigger differences.  The `vi` output parameter is defined as the `nidevice_grpc.Session` message we [discussed earlier](#the-session-message).  The remaining fields, `session_name` and `error_message`, are extra fields.  As a rule of thumb, fields that map directly to the C prototype offer core functionality of the driver while the extra fields are accessories for features specific to NI's Device Server.  If you aren't yet aware of how to use them, that's okay, you can still expect correct behavior by using their default values.  In this situation, the `error_message` field returns the corresponding error message for a non-zero `status` field if an error occurs while initializing the session.  The [General API Differences](https://github.com/ni/grpc-device/wiki/General-API-Differences) section of the [`grpc-device`](https://github.com/ni/grpc-device) wiki describes other subtle differences that exist due to the languages' inherent differences.

**Learning objectives**:

- Identify equivalent gRPC calls and types for source code module.
- Apply reference resource for understanding gRPC calls and types (C API).

## Session Names

[Earlier in this guide](#the-session-message), we introduced the `nidevice_grpc.Session` message defined in `session.proto`.  This message is nested in requests for every method that acts on a session.  When a session is initialized, the response will include a `Session` instance (typically named `vi`) with the `id` field set.  In most situations, it is sufficient to store this value in a variable for use in proceeding calls.  However, occasionally it may be more desirable to specify a unique name for a session instead of an ID.  This can facilitate [reserving sessions](https://github.com/ni/grpc-device/wiki/Session-Utilities-API-Reference#reservereserverequest) by using the session name as the `reservation_id`.

NI's Device Server maintains a mapping of session names to session IDs.  If a name is supplied instead of an ID, the server will lookup the ID for the named session.  For this to work properly though, a unique name needs to be supplied to the server when the session is initialized.  To do so, supply an argument to the `session_name` parameter of the request when initializing the session.

## Migrating existing code modules to gRPC in Python

**Learning objectives for this section**:

- Create a local repository from grpc-device for examples and documentation.
- Create necessary supporting files for client language.
- Apply steps to bring up a gRPC development environment in client language.
- Remember useful strategies for migrating source code modules to gRPC-clients.
- Evaluate feasibility of conversion to gRPC.
- Create equivalent call in gRPC client.
- Create grpc-client codebase with equivalent functionality.

In this section, we will look at how to modify [an existing example](https://github.com/ni/grpc-device/tree/main/examples) in order to use it as a baseline for your application needs.

Before getting started, make sure to cover the following pre-requisites:

1. Create a Local Repository by referencing the [Getting Started section of CONTRIBUTING.md](https://github.com/ni/grpc-device/blob/main/CONTRIBUTING.md#clone-repo).
2. Create and setup a [gRPC client](https://github.com/ni/grpc-device/wiki/Creating-a-gRPC-Client) and [gRPC server](https://github.com/ni/grpc-device#running-the-grpc-server) running in the language of your choice.
   1. This step is important, as this will provide you with the supporting files for each API.
3. For reference, the C Function Reference documentation of each NI driver can be found [here](https://github.com/ni/grpc-device/wiki/C-API-Documentation)

**Learning objectives**:

- Create a local repository from grpc-device for examples and documentation.
- Create necessary supporting files for client language.

### Setting up your gRPC client

The following steps will assume that the learner went through the pre-requisites listed at the beginning of this section and that the `Standard` compiler was used to generate the supporting files and for the module imports. Even so, the process will be the same if the `Better Protobuf` compiler was used (making sure that the corresponding supporting files and module imports are used).

Additionally, the [`measure-record.py`](https://github.com/ni/grpc-device/blob/main/examples/nidcpower/measure-record.py) example will be used as reference for these steps.

1. First off, make sure you import the modules specific to the compiler used (refer again to [Creating a gRPC client](https://github.com/ni/grpc-device/wiki/Creating-a-gRPC-Client) if you haven't done this yet), and any other module needed for your application (for example, `matplotlib`, `numpy`, etc.):

   ```python
   import grpc
   import niscope_pb2 as niscope_types
   import niscope_pb2_grpc as grpc_niscope
   ```

2. After importing the modules, the next step will be to add the `SERVER_ADDRESS`, `SERVER_PORT`, and `SESSION_NAME` `gRPC` parameters to the code:

   ```python
   SERVER_ADDRESS = "localhost"
   SERVER_PORT = "31763"
   SESSION_NAME = "NI-DCPower-Session"
   ```

3. Optionally, add parameters for your instrument resource name, channels and option string when using a simulated instrument session:

   ```python
   # Resource name, channel name and options for a simulated 4147 client. Change them according to
   # NI-DCPower model.
   RESOURCE = "SimulatedDCPower"
   OPTIONS = "Simulate=1,DriverSetup=Model:4147;BoardType:PXIe"
   CHANNELS = "0"
   ```

4. Add the required parameters for your application, for example:

   ```python
   RECORD_LENGTH = 10
   BUFFER_MULTIPLIER = 10
   VOLTAGE_LEVEL = 5.0
   ```

5. Setup the arguments to read when the code is run in a command prompt (cmd). By default, what's usually included as arguments in the `grpc-device` examples are `SERVER_ADDRESS`, `SERVER_PORT`, and `RESOURCE` (the `OPTIONS` string is setup as empty if a resource name is manually entered. If you are using a simulated session and added the code in step 2, there is no need to specify a resource name):

   ```python
   if len(sys.argv) >= 2:
       SERVER_ADDRESS = sys.argv[1]
   if len(sys.argv) >= 3:
       SERVER_PORT = sys.argv[2]
   if len(sys.argv) >= 4:
       RESOURCE = sys.argv[3]
       OPTIONS = ""
   ```

   Note: if you are working with real hardware, make sure to enter the same resource name as the one displayed in NI-MAX (refer to example image below).

   ![nimax_resourcename](Images/nimax_resourcename.png)

6. Create the communication `channel` for the remote host, and create connections to the instrument driver and session services.

   ```python
   channel = grpc.insecure_channel(f"{SERVER_ADDRESS}:{SERVER_PORT}")
   client = grpc_nidcpower.NiDCPowerStub(channel)
   ```

7. Create the following function for error handling:

   ```python
   def check_for_warning(response, vi):
       """Print to console if the status indicates a warning."""
       if response.status > 0:
           warning_message = client.ErrorMessage(
               nidcpower_types.ErrorMessageRequest(vi=vi, error_code=response.status)
           )
           sys.stderr.write(f"{warning_message}\nWarning status: {response.status}\n")
   ```

8. Within a `try` block, start configuring your instrument session by initializing it:

   1. To initialize an instrument session, create a session response handle (in this case `initialize_with_channels_response`) and use the initialize rpc (`InitializeWithChannels`) found in the corresponding `.proto` file, which takes its corresponding message request (`InitializeWithChannelsRequest`) as a parameter and returns its corresponding message response.

      ```python
      try:
          # Initialize the session.
          initialize_with_channels_response = client.InitializeWithChannels(
              nidcpower_types.InitializeWithChannelsRequest(
                  session_name=SESSION_NAME,
                  resource_name=RESOURCE,
                  channels=CHANNELS,
                  reset=False,
                  option_string=OPTIONS,
              )
          )
      ```

   2. Afterwards, create a `vi` handle with the session response handle created previously. This will be used throughout the rest of the code to pass the session handle around and configure the rest of the instrument settings:

      ```python
          vi = initialize_with_channels_response.vi
      ```

9. Continue configuring the rest of your instrument session with the functions required and following a similar format as the session initialize. For example, to configure the `voltage level` of an SMU in our `NI-DCPower` example:

   ```python
   # Set the voltage level.
    configure_voltage_level = client.ConfigureVoltageLevel(
        nidcpower_types.ConfigureVoltageLevelRequest(vi=vi, level=VOLTAGE_LEVEL)
    )
   ```

10. After your session starts, you can add a call to the `check_for_warning` function for error handling:

    ```python
    # Initiate the session.
    initiate_response = client.Initiate(
        nidcpower_types.InitiateRequest(
            vi=vi,
        )
    )
    check_for_warning(initiate_response, vi)  #check for any warnings in the initiate_response handle
    ```

11. After you are done configuring your session, add an `except` block (corresponding to the `try` block created in step 7) to catch and print any raised exceptions:

    ```python
    except grpc.RpcError as rpc_error:
        error_message = str(rpc_error.details() or "")
        for entry in rpc_error.trailing_metadata() or []:
            if entry.key == "ni-error":
                value = entry.value if isinstance(entry.value, str) else entry.value.decode("utf-8")
                error_message += f"\nError status: {value}"
        if rpc_error.code() == grpc.StatusCode.UNAVAILABLE:
            error_message = f"Failed to connect to server on {SERVER_ADDRESS}:{SERVER_PORT}"
        elif rpc_error.code() == grpc.StatusCode.UNIMPLEMENTED:
            error_message = (
                "The operation is not implemented or is not supported/enabled in this service"
            )
        print(f"{error_message}")
    ```

12. Lastly, add a `finally` block at the end to make sure the instrument session is closed:

    ```python
    finally:
        if "vi" in vars() and vi.name != "":
            # Close the session.
            client.Close(nidcpower_types.CloseRequest(vi=vi))
    ```

**Learning objectives**:

- Apply steps to bring up a gRPC development environment in client language.
- Remember useful strategies for migrating source code modules to gRPC-clients.

### Modifying an existing example

1. Open the `.proto` file that corresponds to the driver API you are using in Visual Studio. For example, we will use the NI-DCPower [`measure-record.py`](https://github.com/ni/grpc-device/blob/main/examples/nidcpower/measure-record.py) example found [here](https://github.com/ni/grpc-device/blob/main/examples/nidcpower/measure-record.py) and open the [`nidcpower.proto`](https://github.com/ni/grpc-device/blob/main/generated/nidcpower/nidcpower.proto) file.

    Note: for a better experience with module imports in Visual Studio, make sure to open the folder where the code and `.proto` files reside.

2. Search for the property's message request in the `.proto` file and how it is configured (you can use the keyboard shortcut `CTRL+F` and type `{FUNCTION_NAME}Request`). For this example, we will add the `Aperture Time` property and its message request is found as `message ConfigureApertureTimeRequest`, which includes the following parameters:

   ```proto
   message ConfigureApertureTimeRequest {
     nidevice_grpc.Session vi = 1;
     string channel_name = 2;
     double aperture_time = 3;
     oneof units_enum {
       ApertureTimeUnits units = 4;
       sint32 units_raw = 5;
     }
   }
   ```

3. In the example you are modifying, start by assigning the function you want to add to a variable, and include the required parameters. This should be added inside the first `try` block in the code, after the session initialize section. In this case, the `ConfigureApertureTime` function uses the parameters of `message ConfigureApertureTimeRequest` like so:

   ```python
   # Set the aperture time.
   configure_aperture_time = client.ConfigureApertureTime(
       nidcpower_types.ConfigureApertureTimeRequest(vi=vi, aperture_time=1e-6, units = nidcpower_types.ApertureTimeUnits.APERTURE_TIME_UNITS_NIDCPOWER_VAL_SECONDS)
   )
   ```

   From there, you can adjust the `aperture time` and `units` variables to your needs.

4. Finally, if you are working with real hardware, make sure to change the `RESOURCE` variable at the beggining of the code, to match the resource name in NI MAX, and the `Simulate` parameter in the `OPTIONS` variable to a value of `0`:

   ```python
   RESOURCE = "SimulatedDCPower" # Change this to the hardware resource name used in NI MAX
   OPTIONS = "Simulate=1,DriverSetup=Model:4147;BoardType:PXIe" # Change 'Simulate' to '0' if real hardware is used
   CHANNELS = "0"
   ```

   You can then [run the gRPC server](https://github.com/ni/grpc-device#running-the-grpc-server) and test the new functionality.

**Learning objectives**:

- Create equivalent call in gRPC client.
- Create grpc-client codebase with equivalent functionality.
- Evaluate feasibility of conversion to gRPC.
