If you have a VI like the new [Reference VI](http://vi.openxcplatform.com/) that connects to CAN2-1 and you need CAN2-2 (i.e. the "info" bus for Ford vehicles), you have 2 options:

The destructive option is to modify the solder jumpers on the PCB to switch buses - see the [schematic docs](http://vi.openxcplatform.com/electrical/io.html) for more info.

The non-destructive option is to build a "crossover" cable that connects the CAN2-2 pins on the vehicle side to the CAN2-1 pins on the VI side. You can hard-wire it, or make it switched like in [this example cable](https://plus.google.com/photos/108408483770573977605/albums/5931053064644883953?authkey=CND5nOO_s7nEhQE). The example cable was built with:

* [Molex OBD-II male and female crimp connectors](http://www.digikey.com/catalog/en/partgroup/obd-ii-series/28991)
* [Molex OBD-II male housing](http://www.digikey.com/product-search/en?mpart=0685031602&vendor=900)
* [Molex OBD-II female housing](http://www.digikey.com/product-search/en?mpart=0511161601&vendor=900) 