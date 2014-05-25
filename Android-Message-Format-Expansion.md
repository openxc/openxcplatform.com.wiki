The RawMeasurement type is very limiting and is holding back the Android library from supporting the new types in the [OpenXC message format](https://github.com/openxc/openxc-message-format). This wiki page is a collection of my raw notes while I work towards a refactoring.

* TODO Android library concepts description on openxcplatform.com is out of date. Need to update and add more diagrams
* TODO Accept the reality of special functions in the VehicleService for each interface. The coercion of parameters into the 'resource' argument is confusing. Could the Network interface be pulled out to apps?


When parsing...

* If only name and value -> SimpleVehicleMessage
* If id + data -> CanMessage
* If diagnostic fields -> DiagnosticMessage
* If command_response -> CommandResponse
* If command -> Command
* 