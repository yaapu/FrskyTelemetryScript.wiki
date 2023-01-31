To setup the Yaapu Widget you need to configure up to 4 full screen telemetry pages.

Each page will have the Widget configured to show different information.

To toggle between pages short press the [PAGE] button.

The Widget is configured by changing the page option in the "Widget settings".

Widget valid page options are
1. main screen for single or aggregate view (mandatory)
1. mavlink message history screen  (optional)
1. min/max screen for single or aggregate view (optional)
1. main screen for dual battery view (optional)

**Note: after the files have been copied to the SD card the radio needs to be rebooted to clear all widget caches**

### Index

* [Mandatory steps](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget#mandatory-steps)
* [Optional steps](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget#optional-steps)
* [Sensor discovery](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget#sensor-discovery)
* [Configuration menu](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget#how-to-access-the-script-configuration-menu-while-in-widget-mode)
* [Notes](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget#notes)

### Mandatory steps

**Note: starting with version 1.8.0 the blue theme is not necessary anymore**

From the model page

![horus_wstep1](https://user-images.githubusercontent.com/30294218/215882266-7df2cd85-13c1-495c-a365-c883742586b4.png)


1. long press [TELE] to enter telemetry page setup

![horus_wstep2](https://user-images.githubusercontent.com/30294218/215882310-4595d3c7-e769-4e40-94c9-e2c50502d11c.png)

2. short press [ENCODER] and use the encoder to change the "Layout" to full screen, confirm with [ENCODER] and press [RTN] to exit from the "Layout" setup

![horus_wstep3](https://user-images.githubusercontent.com/30294218/215882458-4389fff5-472f-454c-940a-326c9d0d1215.png)

3. uncheck "Top Bar" and "Sliders+Trims"

![horus_wstep4](https://user-images.githubusercontent.com/30294218/215882537-9e30ed98-6bc9-4afc-bad0-e456804bd771.png)

4. select "Setup widgets" and press [ENCODER], you'll be presented with a full screen empty widget layout

![horus_wstep5](https://user-images.githubusercontent.com/30294218/215882561-4702fa61-5b6b-46d9-b317-62619ccacb55.png)

5. short press [ENCODER] to assign a widget to the layout, the first available widget will be shown, "Gauge" in this example

![horus_wstep6](https://user-images.githubusercontent.com/30294218/215882653-69671e77-c508-4275-8807-cabbb4eeba1c.png)

6. scroll the encoder until you see the Yaapu scritp main display

![horus_wstep7](https://user-images.githubusercontent.com/30294218/215882686-0e237765-3e88-4104-88a5-dbe1702e4115.png)

7. press [ENCODER] to confirm the widget selection

![horus_wstep8](https://user-images.githubusercontent.com/30294218/215882740-af4045bb-776f-4a18-add3-6e516ed8a0f5.png)

8. press [RTN] to return to the telemetry pages setup

![horus_wstep9](https://user-images.githubusercontent.com/30294218/215882767-2142d837-7a4b-4061-ba0e-556c6a66592b.png)

**Note:**

_Widget version 1.8.0 and above do not require to dedicate a telemetry page to message history._
_To access messages it is now possible to define a "page toggle channel" from the config menu assigned to to a switch or slider. By using a 3 pos switch, a "low" value displays the main screen whereas mid and high displays the message screen._


9. next add a new telemetry page by pressing [PAGE] to select the plus icon

![horus_wstep10](https://user-images.githubusercontent.com/30294218/215882802-0531af85-ed65-4d9b-9e14-75a3f067733b.png)

10. press [ENCODER] to create a new page, the Yaapu widget instance of this page will hold the mavlink message history

![horus_wstep11](https://user-images.githubusercontent.com/30294218/215883009-6eff382d-000c-4e94-92ff-a834537d5f11.png)

11. uncheck "Top Bar" and "Sliders+Trims"

![horus_wstep12](https://user-images.githubusercontent.com/30294218/215883072-3ab20a1a-0455-415c-9031-5e08eb40afb9.png)

12. select "Setup widgets" and press [ENCODER], you'll be presented with a full screen empty widget layout

![horus_wstep13](https://user-images.githubusercontent.com/30294218/215883103-cc935cb9-3c29-41e9-813c-35f1258ab683.png)

13. short press [ENCODER] to assign a widget to the layout, the first available widget will be shown, "Gauge" in this example

![horus_wstep14](https://user-images.githubusercontent.com/30294218/215883181-35e2138c-65e5-4ee0-981a-a62188df3453.png)

14. scroll the encoder until you see the Yaapu scritp main display

![horus_wstep15](https://user-images.githubusercontent.com/30294218/215883207-2d206378-d2c8-4212-a1d8-962573de46d3.png)

15. confirm the selection with [ENCODER]

![horus_wstep16](https://user-images.githubusercontent.com/30294218/215883312-943bd87c-1200-4795-ae5a-4dba723489e3.png)

16. long press [ENCODER] to enter the widget menu

![horus_wstep17](https://user-images.githubusercontent.com/30294218/215883355-96b55e08-9d33-473e-9c6a-2c647ee8fb16.png)

17. select "Widget settings" to enter the Yaapu widget options menu

![horus_wstep18](https://user-images.githubusercontent.com/30294218/215883400-a59faac5-e2de-4948-86b1-6956d13b3947.png)

18. press [ENCODER] (1 will start blinking) and change the "page" option to 2

![horus_wstep19](https://user-images.githubusercontent.com/30294218/215883469-da87cb06-4d22-4217-9b5b-7655098e7dfe.png)

19. press [RTN] to display the mavlink message history screen 

![horus_wstep20](https://user-images.githubusercontent.com/30294218/215883500-55174d03-b3ef-4711-b4ab-2c5ad1303935.png)

20. press [RTN] to return to the main telemetry setup page

![horus_wstep21](https://user-images.githubusercontent.com/30294218/215883581-03d70c07-b348-41b0-ae88-9e640c081797.png)

**Turn your radio OFF and ON, the Yaapu widget should start at Power On!**

### Optional steps

To display the min/max screen repeat the steps from 9 to 20, you have to add an extra Yaapu full screen widget and set the script "page" option to 3 (step 18)

To display dual battery screen repeat the steps from 9 to 20, you have to add an extra Yaapu full screen widget and set the script "page" option to 4 (step 18)

**Turn your radio OFF and ON, the Yaapu widget should start at Power On!**

### Sensor discovery

**Note: with passthrough telemetry (protocol 10) sensor discovery is optional, the widget works just fine without it!**

Now from the Yaapu widget page long press [MDL]

![horus_wstep22](https://user-images.githubusercontent.com/30294218/215883670-8a59e346-4089-447f-aa4e-a3649849b31a.png)

press [PAGE] and select the telemetry page

![horus_step1b](https://user-images.githubusercontent.com/30294218/215883775-3d4aa0b9-8f52-4588-a87d-13c107734cdf.PNG)

run "Discover new sensors", press [RTN] twice to go back to the Yaapu widget while discovery is running (do not stop sensor discovery)

As a last step from the Yaapu widget page long press [MDL]

![horus_wstep22](https://user-images.githubusercontent.com/30294218/215883670-8a59e346-4089-447f-aa4e-a3649849b31a.png)

use the encoder to select the telemetry page: 

all sensors should have been discovered

stop discovery and press [RTN] twice to go back to the Yaapu widget

**Note: in order for discovery to work the telemetry link has to be active!**

### How to access the script configuration MENU while in Widget mode

From any of the telemetry pages, (the Yaapu main widget page in this example)

![horus_wstep22](https://user-images.githubusercontent.com/30294218/215883670-8a59e346-4089-447f-aa4e-a3649849b31a.png)

long press [SYS] to enter the Radio Setup

![horus_wstep23](https://user-images.githubusercontent.com/30294218/215883938-cc269dff-3be7-4e96-95da-bf3c7731e6f1.png)

press [PAGE] to select the "SD CARD" tab

![horus_wstep24](https://user-images.githubusercontent.com/30294218/215883998-bc78f2c8-9618-49b7-99b1-a883a262a741.png)

browse to the /SCRIPTS/YAAPU folder

![horus_wstep25](https://user-images.githubusercontent.com/30294218/215884041-c0594e25-8c22-4ef4-b154-827914b72026.png)

and run the "menu.lua" or "menu.luac" file by pressing [ENCODER] and selecting the "Execute" option

![horus_wstep26](https://user-images.githubusercontent.com/30294218/215884083-caf025db-4df0-4e2b-a752-0692233d3a55.png)

this will show the Yaapu script configuration menu

![horus_wstep27](https://user-images.githubusercontent.com/30294218/215884135-2977b31d-7900-428e-a50c-ae5c4caf2f86.png)

all changes are saved automatically.

Exit from the menu script by long pressing [RTN], then short press [RTN] twice to return to the main model telemetry page

![horus_wstep28](https://user-images.githubusercontent.com/30294218/215884215-a335b732-0088-4fab-b074-75fdb6860376.png)

### Notes

Extra telemetry pages can be added to show whatever widget the user wants to, the Yaapu widget will be running in the background and all telemetry related events will be vocally reported.
This allows to leverage the full OpenTX flexibility while the Yaapu script is running.

While the "menu.lua" [configuration menu](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget#how-to-access-the-script-configuration-menu-while-in-widget-mode) is running all the widgets are stopped (execution is frozen) and all telemetry info received while in the configuration menu is lost, this is an OpenTX limit, i.e. while a one time script is running all other LUA script are stopped, the user has to keep this in mind when launching the configuration menu while flying!.

While in the menu the flight timer is not stopped or reset and once back to the telemetry page it will report the correct flight time.