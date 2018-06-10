# Welcome to the AT-Serial wiki!
When you work on an IOT project , It is quite common task to interact with a serial device via AT commands. Through this project the user can build a self executable jar , which exposes a RESTish interface , that allows you to interact with such a device . A serial device can be thought as an interface to which the user can send commands to expecting a known outcome or can poll for an asynchronous response from the serial device . An example of such device would be a SIM 900 GSM module or an AT based Zigbee module.

# Introduction 
Interacting with the serial device is usually a straight forward task , However
1. It becomes really cumbersome to send every command in an hardcoded fashion . 
2. Also a serial device is usually asynchronous , meaning that the users command response will also be mixed up with another command response from the device .  

This project provides a better abstraction of the serial device and it will enable the user to do , for example build a test automation framework, with cleaner code using a well defined and tested interface and relieve the user of response parsing activity .  The jar spawns a server (default port 4444) , Which the user can post RESTish commands and expect an output . The jar can be run in any device that supports java (even a raspberry pi) and can be run for days . For example it is possible to build a device testing farm using this approach.

**This project requires the user to define the command once (as different devices use different commands) and then you are all set !**
***


# Instructions 
To build this project , you need java and maven to be installed in your PC . 
1. Download the project on to your local PC . You will find two modules(at-commands and at-serial-abstraction). Open the ATSerialCommand.java file in the at-commands module 
2. Define your commands . Command has three parts , the command name , the command type and an expected response . For example ZB_NTABLE("AT+NTABLE", CommandType.SEND, "Ntable:") . Here , the first parameter is the command string , the command type is send(means that it will be sent to the serial device) and the last parameter is the expected response . You can also use regular expressions to match the expected response 
3. once the command has been defined , navigate to the root project , then to the directory at-serial-abstraction/target . There you will find the at-agent.jar created 
4. You can star the jar as follows  **java -jar at-agent.jar -pd /dev/cu.SLAB_USBtoUART -baud 115200**, Where -pd stands for the port descriptor of the pseudo serial device -baud refers to the baud rate (the default port is 4444) 
5. Once started the service can be accessed via a http client (Please remember that the content-type should be application/json) 
POST to -> http://localhost:4444 (content-type: application/json) payload : {"command":"ZB_NTABLE","commandParameters":["00","0000"]} , Here command params is a JSON array , If the command does not have command parameters ignore commandParameters
6. Here is a sample response {"commandStatus":"SUCCESS","commandDuration":0.01,"commandOutput":["NTABLE:0000,00","LENGTH:00"]}. The command status can be SUCCESS, ERROR or TIMEOUT 
 






 
