## requires widget version 2.x.x (for 1.9.x versions check [here](https://github.com/yaapu/FrskyTelemetryScript/wiki/Installation-on-Horus-radios-for-widget-version-up-to-1.9.6))


### Updating to a newer version

simply overwrite the old version with the new one

**Note: if coming from version 1.9.x**
* move all model cfg files from /SCRIPTS/YAAPU/CFG/ to /WIDGETS/yaapu/cfg/
* move map tiles from /SCRIPTS/YAAPU/IMAGES/maps to /IMAGES/yaapu/maps


### Steps for a proper installation
* flash your radio to the latest OpenTX/EdgeTX release
* enable lua support by checking the relevant options prior to flashing your radio with Companion

![luac_option](https://user-images.githubusercontent.com/30294218/59287407-e30d3f00-8c71-11e9-8e4a-f47b5cbc3ac7.png)

Copy the contents of the [OTX_ETX/color_common/SD](https://github.com/yaapu/FrskyTelemetryScript/tree/master/OTX_ETX/color_common/SD) folder to the root of your radio SD Card.

Next copy the radio specific files: based on your radio LCD resolution copy the contents of the relevant [/OTX_ETX/resolution/SD](https://github.com/yaapu/FrskyTelemetryScript/tree/master/OTX_ETX/) folder to your radio SD Card.

**Note: to find the correct resolution for your radio check the [Readme.md](https://github.com/yaapu/FrskyTelemetryScript/tree/master/OTX_ETX/README.md) file**

* Make sure you have the following folders
    * /WIDGETS/yaapu
    * /WIDGETS/yaapu/sounds
    * /WIDGETS/yaapu/cfg
    * /WIDGETS/yaapu/lib
    * /WIDGETS/yaapu/images

* For offline maps support you also need the **/IMAGES/yaapu/maps** folder, check below for more info

**Note: Power cycle the radio to clear widget caches!**

* Follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget) to setup the script as an OpenTX full screen widget.

* For offline GPS maps functionality, follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-configure-the-Mapping-Widget) to download and setup the maps

The correct folder structure of your SD card should be like

- /WIDGETS/yaapu/main.lua
- /WIDGETS/yaapu/main.luac
- /WIDGETS/yaapu/menu.lua
- /WIDGETS/yaapu/menu.luac
- /WIDGETS/yaapu/cfg
- /WIDGETS/yaapu/images
- /WIDGETS/yaapu/lib/
- /WIDGETS/yaapu/sounds/en
- /WIDGETS/yaapu/sounds/it
- /WIDGETS/yaapu/sounds/fr
- /WIDGETS/yaapu/sounds/de
- /IMAGES/yaapu/maps

![image](https://user-images.githubusercontent.com/30294218/201855062-2bfca6bc-9195-4c95-beb2-b99dd4946c41.png)


#### Enable OpenTX sensor logging to SD card (optional)

Logging of sensor data (GPS for instance) to your SD card is possible by using the built in OpenTX logging facilitiy, check this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors) to setup your system. 