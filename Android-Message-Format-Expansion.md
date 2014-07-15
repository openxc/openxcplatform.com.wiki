The RawMeasurement type is very limiting and is holding back the Android library from supporting the new types in the [OpenXC message format](https://github.com/openxc/openxc-message-format). This wiki page is a collection of my raw notes while I work towards a refactoring.

Expanded API for VehicleManager:

```
// Sends a request and registers the callback to receive the response. Returns   
// immediately after sending.
// TODO how do we go from a request to the key that should be used to match its response? Do we required that
// the key of a request matches its response? Seems alright.                                                    
void request(VehicleMessage message, VehicleMessage.Listener callback);          
                                                                                 
// Sends a request and waits up to X seconds to receive a response. Returns a    
// response or throw an exception if it times or out has an error. Blocking.
VehicleMessage request(VehicleMessage message); // sets up a private listener and blocks waits for it to receive a response                                                                                                              
                                                                                 
// Send a request or command, but don't care about a response. Returns           
// immediately after sending                                                     
void send(VehicleMessage);  
```

test adding listener to VehiclEManager for:                                      
                                                                                 
* commandresponse                                                                
* diagresponse                                                                   
* canmessage                                                                     
                                                                                 
then inject a message into the source and make sure the listener gets it. most   
of the parts of this are already tested, this is an integration test             
                                                                                 
modify enabler to filter on a particular can message, log it                     
                                                                                 
* does VI support receiving protobuf?   