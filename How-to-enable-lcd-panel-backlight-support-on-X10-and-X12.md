**Note: version 2.x does not require this steps anymore**

On the Horus radios the script can trigger the lcd panel backlight on selected events and alerts.

To enable this feature please follow the next few steps

from the model page

![horus_wstep1](https://user-images.githubusercontent.com/30294218/215983458-315b12b7-e919-4565-8a4e-f5c794e1ea30.png)


long press [MDL] to access the model setup screen

![horus_lcd_s1](https://user-images.githubusercontent.com/30294218/215983489-5e83d868-39df-4460-9b1e-3839dafcb23b.png)

press [PAGE UP/DOWN] and select the "Logical Switches" page 

create a new logical switch that will turn true when the global variable GV9 is set to 1

![horus_lcd_s2](https://user-images.githubusercontent.com/30294218/215983530-3e58635a-9176-4185-bbab-727b299b0c39.png)

**Note: the switch number does not matter as long as you use GV9 in the definition**

now press [PAGE UP/DOWN] and select the "SpecialFunctions" page 

create a new function that will turn the backlight on when the logical switch previously created evaluates to true

![horus_lcd_s3](https://user-images.githubusercontent.com/30294218/215983555-c406ceb0-2947-4fbe-a6bc-f83cae8c3bf0.png)

**Note: the function number does not matter as long as you use the switch created in the previous step**

done, this is it!