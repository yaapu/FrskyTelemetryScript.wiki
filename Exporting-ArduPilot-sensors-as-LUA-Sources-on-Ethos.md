**Warning: once a model is bound to a LUA Source with the procedure outlined below before rremoving the widget from the SD Card you will need to "deselect" the LUA Sources from the "edit model" menu, failing to do that will corrupt the model**

Starting with version 1.0.0 beta1 the Yaapu Telemetry Widget exposes to Ethos telemetry values as LUA Sources.

The widget exposes the following LUA Sources

|Sensor name|
|---|
|ArmStatus|
|FlightMode|
|Voltage|
|Current|
|Battery|
|Heading|
|Altitude|
|GPSAltitude|
|AirSpeed|
|GroundSpeed|
|VSpeed|
|Rpm1|
|Rpm2|
|Throttle|
|Roll|
|Pitch|

The sources need to be "selected" from the "lua" screen for each model you wish to use them with!

![image](https://github.com/user-attachments/assets/0c93f81f-66b0-4696-8445-99a31a911de8)
![image](https://github.com/user-attachments/assets/c9c35886-89a7-48db-b052-8ec0e42b7690)


once selected they will be updated and available in other widgets/scripts/functions


![image](https://user-images.githubusercontent.com/30294218/201526152-21696cfa-727e-4867-af10-702b746313c4.png)

