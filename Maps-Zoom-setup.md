Zoom control requires setting up a 3 level radio channel in the MIXERS tab

Zoom control is independent from the availability of the corresponding tiles, regardless of zoom level when some tiles are not present the widget falls back to the “no map data” default tile.
How does zoom work?
The widget monitors the “zoom channel” set in the config script, it should be a 3 pos switch, leave it in middle during setup so you’ll be sure it won’t change zoom.
Now define a min and max zoom levels, don’y worry about having the tiles, let’s get the control working first.
When the switch is NOT in the middle position the widget will keep changing zoom like if you kept the zoom + or - button pressed, as soon as you move it back to the middle zooming in/out will stop.
You can control how fast the widget will zoom in/out by setting the emulated wheel delay
To slow things down set it to 1.0 sec (if your emulated wheel channel is NOT in the middle position zoom will increase/decrese every 1sec)

### Examples:
 - CH31 by using a 3 position switch
 - CH32 by using trims

![image](https://user-images.githubusercontent.com/30294218/207025868-c807eae7-851a-4143-95ac-304a719955d7.png)

If zoom transitions are too fast please set the desired delay in the config menu

![image](https://user-images.githubusercontent.com/30294218/210094452-75e76f41-e72a-4958-ac01-71086c1e83df.png)

