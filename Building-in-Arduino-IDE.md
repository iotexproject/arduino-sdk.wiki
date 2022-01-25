 # Installing the library

Using the Arduino IDEs built-in Library Manager, install the IoTeX-Client library

# Dependencies

Using the Arduino IDEs built-in Library Manager, also install the following libraries:

- [WiFiNINA](https://github.com/arduino-libraries/WiFiNINA)
- [FlashStorage](https://github.com/cmaglie/FlashStorage)

# Using the library in your sketches

Include the IoTeX-Client main header in your Arduino Sketch:

`#include <IoTeXClient.h>`

Create the `Connection` object, passing the connection details:

```
const char ip[] = "gateway.iotexlab.io";
const char baseUrl[] = "iotexapi.APIService";
const int port = 10000;
Connection<Api> connection(ip, port, baseUrl);
```

You can find examples of most of the library methods under the [examples](https://github.com/as-iotex/iotex-arduino/tree/master/examples) directory

# Debug logs

Debug logs are disabled by default. Follow the instructions below to enable them

## Setting debug log level at run time

The log level can be set at runtime using the `IotexHelpers` global object

### Setting per module log level

You can set the log level for a specific module. The existent log modules are:  

- "GENERAL"
- "HTTP"
- "CONTRACT"

Simply call the following method on the `IotexHelpers` global object:  
`void setModuleLogLevel(const std::string& module, IotexLogLevel level)`

Eg. This will set the HTTP log level to `DEBUG`:  
`IotexHelpers.setModuleLogLevel("HTTP", IotexLogLevel::DEBUG);`

### Setting the log level globally

You can also set the log level globally for all modules.

Simply call the following method on the `IotexHelpers` global object:  
`void setGlobalLogLevel(IotexLogLevel level)`

Eg. This will set the log level globally to `DEBUG`:  
`IotexHelpers.setGlobalLogLevel(IotexLogLevel::DEBUG);`