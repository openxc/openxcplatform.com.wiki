This page captures the requirements of as many reasonable use cases we could think of:

* [Only send data that has been subscribed to by a host device](https://github.com/openxc/cantranslator/issues/102)
* [Add support for request/response style CAN message](https://github.com/openxc/cantranslator/issues/24)
* [Allow querying the CAN translator to see what types of data are actually available](https://github.com/openxc/cantranslator/issues/9)
* [Make send_same a property of the subscription, not the CAN translator](https://github.com/openxc/cantranslator/issues/8)
* [Allow JSON value to be an object with arbitrary keys](https://github.com/openxc/cantranslator/issues/1)
* [Allow dynamically adding/removing CAN signal definitions at runtime](https://github.com/openxc/cantranslator/issues/120)
* [Allow compiling with support for multiple vehicles at a time](https://github.com/openxc/cantranslator/issues/119)
* [Allow switching to bootloader and reflashing by software command via USB](https://github.com/openxc/cantranslator/issues/118)
* [Emulate an ELM327](https://github.com/openxc/cantranslator/issues/116)
* [Optimize firmware for sustained writes back to CAN](https://github.com/openxc/cantranslator/issues/83)
* [Send debug log messages over a separate USB bulk endpoint](https://github.com/openxc/cantranslator/issues/42)
* [Return CAN write status back via USB](https://github.com/openxc/cantranslator/issues/41)

## USB

Since over USB we have the option of created separately named bi-direcitonal pipes, we split up the different types of I/O to different endpoints. It's possible we could use different USB configurations, but I think that's harder to switch between without reconnecting to the device.

**Translated Endpoint**

* Output - translated vehicle data in the [OpenXC message format](https://github.com/openxc/openxc-message-format) 
* Input - translated vehicle data or [OpenXC-style commands](http://openxcplatform.com/cantranslator/definitions/mappings.html#device-to-vehicle-commands) - these are firewalled by the firmware build, so they may or may not actually get un-translated and written to the CAN bus.

**Passthrough Endpoint**

* Output - vehicle data in the [OpenXC passthrough message format](https://github.com/openxc/openxc-message-format) 
* Input - vehicle data in the passthrough format that should be written back to the CAN bus (bus 1 or 2 must be defined in the message)

**ELM327 Endpoint**

* Output - emulated ELM327 output based on whatever commands were sent on the input channel
* Input - ELM327 commands

**Debug Endpoint**

This is an output-only endpoint - instead of using UART for debug logging messages, send them over this separate endpoint and adapt the openxc-* Python tools to be able to read and cat the log.

**Write Request Status Endpoint**

Not sure I like this - it would make more sense as a response to a control request, but streamed writes will be using bulk transfers.

### Control Commands

* Switch UART mode
* Set active CAN message set (i.e. switch between vehicles)
* CRUD translated signals on the fly
* Request a list of available signal sets
* Change the active signal set
* Request a list of available translated signals
* Register to receive a certain translated signal
    * At registration time, optionally put requested frequency
    * At registration time, optionally request that the same valued signals be sent or not
    * For updatding frequency or send_same property, just re-register - should update
* Enable/disable listening for all signals
* Enable/disable passthrough channel (only effects USB)
    * Is it necessary to explicitly enable/disable the passthrough? Can we detect if anyone has actually connected to it, i.e. wait for the first bulk IN packet? On the PIC32 we have the recurring issue of blocking waiting for the host to grab the packet, but there really should be an interrupt for that.
* Switch to bootloader for reflashing

## UART

Since the UART interface only has a single I/O channel, we will implement:

* Different modes to determine what type and format of output is active
    * Translated mode - same as translated endpoint on USB
    * Passthrough Mode - same as passthrough endpoint on USB
    * ELM327 Mode - same as ELM327 endpoint on USB
* Special control commands to switch modes and perform other control-related tasks
    * UART should accept the same control commands as USB, albeit in a different format