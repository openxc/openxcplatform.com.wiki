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

**OpenXC Data Endpoint**

* Output - translated vehicle data in the [OpenXC message format](https://github.com/openxc/openxc-message-format) and vehicle data in the [OpenXC passthrough message format](https://github.com/openxc/openxc-message-format) intermingled, separated by newlines as usual.
* Input - translated vehicle data or [OpenXC-style commands](http://openxcplatform.com/cantranslator/definitions/mappings.html#device-to-vehicle-commands) - these are firewalled by the firmware build, so they may or may not actually get un-translated and written to the CAN bus. Also vehicle data in the passthrough format that should be written back to the CAN bus (bus 1 or 2 must be defined in the message).

**Done**

We need the extend the OpenXC message format to include diagnostic message requests and responses.

**Logging Endpoint**

This is an output-only endpoint - instead of using UART for debug logging messages, send them over this separate endpoint and adapt the openxc-* Python tools to be able to read and cat the log.

**Done**

### Control Commands

**First Pass**

Implement these first:

Control command 0x83 (will contain all commands, with command name in a JSON field so we can use the same format across USB, UART, network, etc)

* Create / delete diagnostic request (either one time or recurring)

```
{ "command": "diagnostic_request",
  "request": {
    "bus": 1,                                                                                            
    "id": 1234,                                                                                         
    "mode": 1,                                                                                          
    "pid": 5,                                                                                           
    "payload": "0x1234"
  },
  "frequency": 1
}
```

The `bus+id+mode+pid` key is unique, so if you send a create request with that key twice, it'll overwrite the existing one (i.e. it will change the frequency, the only other parameter). To cancel a recurring request, send this command with the frequency set to 0. This same message should be able to be received from UART, routed to the same code 

**Done**

**Second Pass**

* Enable/disable passthrough output for messages and buses, configure properties of each (actually this will allow configuring all bus properties on the fly

```
{ "command": "configure_bus",
  "buses": {
    "hs": {
        "controller": 1,
        "speed": 500000,
        "raw_can_mode": "unfiltered",
        "raw_writable": true,
        "max_message_frequency: 1,
        "force_send_changed": true,
        "enabled": false
    }
  }
}
```

* CRUD translated signals on the fly and messages (For filtered passthrough output)

```
{ "command": "configure_message",
  "action": "configure",
  "message": {
      "bus": "hs", // TODO should this accept bus number or name?
      "id": 42,
      "enabled": true,
      "max_frequency": 0,
      "force_send_changed": true,
      "max_signal_frequency": 0,
      "force_send_changed_signals": true
  }
}
```

```
{ "command": "configure_message",
  "action": "delete",
  "message": {
      "bus": "hs",
      "id": 42
  }
}
```

* Request a list of available translated signals - two modes, one which gives all signal details, one which only gives names and ranges (if known)

This should return the complete configuration - it's up to the receiver to parse out the part they want, be it the buses, messages, signals, diagnostic requests, etc. Want to keep the VI code as simple as possible - we just need a method to convert the entire runtime into a JSON object representing the configuration (it should be identical to the VI firmware config file format!).

```
{ "command": "get_configuration"}
```

* Switch UART mode
* Set active CAN message set (i.e. switch between vehicles)
* Request a list of available signal sets
* Change the active signal set
* Register/unregister to receive a certain translated signal
    * At registration time, optionally put requested frequency
    * At registration time, optionally request that the same valued signals be sent or not
    * For updating frequency or send_same property, just re-register - should update
* Switch to bootloader for reflashing

## UART

Since the UART interface only has a single I/O channel, we will implement:

* Different modes to determine what type and format of output is active
    * OpenXC data mode - same as data mode endpoint on USB
    * ELM327 Mode
        * Output - emulated ELM327 output based on whatever commands were sent on the input channel
        * Input - ELM327 commands
* Special control commands to switch modes and perform other control-related tasks
    * UART should accept the same control commands as USB, albeit in a different format
    * Switch mode - data mode or ELM327 mode