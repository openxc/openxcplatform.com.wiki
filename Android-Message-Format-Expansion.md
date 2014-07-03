The RawMeasurement type is very limiting and is holding back the Android library from supporting the new types in the [OpenXC message format](https://github.com/openxc/openxc-message-format). This wiki page is a collection of my raw notes while I work towards a refactoring.

* Run instrumentation tests locally on the same basic android emulator, see what is up.
* in BytestreamDataSourceTest
    * // TODO test that received good binary means handlemessage is called
    * // TODO test receiving multiple messages in the same callto read()
* Finish tests on VehicleManager
* Convert VehicleManager -> Apps and AbstractQueued... to use EventBus - it's
not really VehicleMessage specific
* TODO Android library concepts description on openxcplatform.com is out of date. Need to update and add more diagrams
* TODO Accept the reality of special functions in the VehicleService for each interface. The coercion of parameters into the 'resource' argument is confusing. Could the Network interface be pulled out to apps?

## Message Types

* AbstractVehicleMessage - includes timestamp and all messages extend this, but this is never instantiated or directly sent over AIDL 
* VehicleMessage - name and arbitrary fields as a map (Measurement classes know which fields to grab
* SimpleVehicleMessage - name and value
* DiagnosticMessage
* Command
* CommandResponse

Unlike RawMeasurement, apps can actually uses these classes! "Measurement" types are sugar on top of this but are not required.

## Stream handlers

Merge functional of BytestreamBuffer into a "StreamHandler" for each possible data format.

```
Data arrives as bytes...
If no stream handler set, check first if it contains JSON, then set stream handler
Pass bytes to stream handler, which keeps the bytes internally in whatever format is best
    String for JSON so it can call substring
    Simple byte[] for protobuf
StreamHandler.parseNextMessage()
    does whatever it needs to break out the next message from the stream using the handler's format
    passes the chunk of data to the Formatter for the particular type, which returns a VehicleMessage
```

Question here - all Message types must have a common parent if the Formatter.deserialize(...) is going to return something. I think that is OK - add an abstract function to the common parent to write it out to a Parcel. 

## VehicleManager / VehicleService

Instead of just receive(RawMeasurement), add a function for each time. Simpler than having 1 type with a field you check for the actual type.

When parsing...

* If only name and value -> SimpleVehicleMessage
* If id + data -> CanMessage
* If diagnostic fields -> DiagnosticMessage
* If command_response -> CommandResponse
* If command -> Command
* else -> VehicleMessage