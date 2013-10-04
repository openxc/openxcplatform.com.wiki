These are some brief notes on how you can use 1 VI to bench test another, by running a 2 node CAN network.

**Requirements**

* The openxc Python library
* You must be able to build the VI firmware from source
* 2 VIs
* A female-female OBD-II cable, or whatever combination of cable ends you need to connect one VI directly to another
* 120 ohm resistors across the H/L CAN wires in that cable or...
    * If one VI is a chipKIT, there are jumpers you can flip to enable 120 ohm resistors on each CAN controller (only one of the VIs needs the resistors)
    * If one VI is a Ford prototype, that has the termination resistors enabled by default on version 1.0. In an updated version that may change, as this is actually a mistake - they should have been only available if you short a solder jumper.

For the cable what I recommend is 2 [female OBD-II connectors from Molex](http://www.digikey.com/product-search/en?mpart=0511151601&vendor=900) (with the matching [crimp connectors](http://www.digikey.com/product-search/en?mpart=0504208000&vendor=900) and a [crimper](http://www.digikey.com/catalog/en/partgroup/premiumgrade-obd-ii-50420/22595)) wired together with 120ohm resistors crimped directly into one end of the cable (some [pictures of the cable I made](https://plus.google.com/photos/108408483770573977605/albums/5931052847037606033?authkey=CMeO7oewgMP2bA)). I also recommend including the 12v and a ground wire, and shaving off a little ring of insulation on each at one end of the connector so you can inject bus power and test that as well. Just make sure to offset them by a half inch so they don't short out.

**Preparing the transmitter**

1. Decide which of the VIs is the transmitter, and which you want test receiving on
1. Follow the normal build process for the transmitter board in the vi-firmware repository - you can configure it as a "passthrough" build, or any other vehicle build actually, as long as the bus speeds match the ones you are testing. There is only one change - instead of just "make", run "make transmitter". This changes 2 things: it enables the bus in a writable mode and it changes the USB product ID from 1 to 2, so you can address the "transmitter" VI independently from the receiver.

**Preparing the receiver**

Compile the VI firmware for the receiver as usual, but instead of just "make", run "BENCHTEST=1 make". This configures the buses as writable so that your VI under test can ACK the CAN messages. If nobody on the bus ACKs, you will receive nothing. In a car there are usually many other things ACKing, so we can be "listen only".

**Sending data on the bus**

You need a pre-recorded raw CAN trace file from a vehicle. You can program a VI in passthrough mode, then use openxc-dump to receive the raw messages - point that at a file on disk to create a trace.

With the trace in hand at "raw-can-trace.json":

```
$ openxc-control writeraw --usb-product 2 -f raw-can-trace.json
```

That will send all of the message in the file with the correct spacing according to the timestamps. Since I often want the bus to continue sending messages, I loop it like this:

```
$ watch -n 0 openxc-control writeraw --usb-product 2 -f raw-can-trace.json
```

which will cause the command to be run continuously

**Receiving data**

Receive data as usual, as if it was a real car.