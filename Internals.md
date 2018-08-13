## Class Diagram
### Top View (manage.py)
```
                              <<interface>>
+---------------+  1      *  +-------------+
|  v :Vehicle   |<>----------+    :Part    |
+---------------+            +-------------+
|+ add()        |            |+ run()      |
|+ start()      |            |+ shutdown() |
|+ update_parts |            +-------------+
|+ stop()       |
+---------------+
```

These are the parts used in the manage.py genereated with donkey2 template.
* clock:Timestamp
* cam:PiCamera
* contoller:JoystickContrller
* plot_condition_part:Lambda(pilot_condition)
* kl:KerasCategorical
* drive_mode_part:Labmbda(drive_mode)
* steering:PWMSteering
* throttle:PWMThrottle
* tub:TubWriter

> `Lambda` is a helper class that turns a function into a donkey part.

### Parts Graph
```
          PARTS                      CONNECTIONS                 Memory (memory.py)
         =======                    =============               ====================
+-------------------------+
| Timestamp               o------->+                            timstamp
+-------------------------+        |
                                   |
+-------------------------+        |
| PiCamera                o--------->+                          cam/image_array
+-------------------------+        | |
                                   | |
+-------------------------+        | |
| Joystic Controller      i<---------+                          cam/image_array
|        or               o----------->+                        user/angle
| Local Web Controller    o------------->+                      user/throttle
|                         o--------------->+                    user/mode
|                         o----------------->+                  recording: RC for TubWriter
+-------------------------+        | | | |   |
                                   | | | |   |      
+-------------------------+        | | | |   |      
| Lambda(pilot_condition) i<---------------+ |                  user/mode
|                         o------------------->+                run_pilot: RC for KerasCategorical
+-------------------------+        | | | | | | |
                                   | | | | | | |
+-------------------------+        | | | | | | |
| KerasCategorical        i<---------+ | | | | |
|                         o--------------------->+              pilot/angle
|                         o----------------------->+            pilot/throttle
|                         c<-------------------+ | |            run_condtion=run_pilot
+-------------------------+        | | | | | |   | |
                                   | | | | | |   | |
+-------------------------+        | | | | | |   | |
| Labmbda(drive_mode)     i<-----------+ | | |   | |            user/angle
|                         i<-------------+ | |   | |            user/throttle
|                         i<---------------+ |   | |            user/mode
|                         i<---------------------+ |            pilot/angle
|                         i<-----------------------+            pilot/throttle
|                         o------------------------->+          angle
|                         o--------------------------->+        throttle
+-------------------------+        | | | | | |       | |
                                   | | | | | |       | |
+-------------------------+        | | | | | |       | |
| PWMSteering             i<-------------------------+ |        angle
+-------------------------+        | | | | | |         |
                                   | | | | | |         |
+-------------------------+        | | | | | |         |
| PWMThrottle             i<---------------------------+        throttle
+-------------------------+        | | | | | |
                                   | | | | | |
+-------------------------+        | | | | | |
| TubWriter               i<-------+ | | | | |                  timestamp
|                         i<---------+ | | | |                  cam/image_array
|                         i<-----------+ | | |                  user/angle
|                         i<-------------+ | |                  user/throttle
|                         i<---------------+ |                  user/mode
|                         c<-----------------+                  run_condtion=recording
+-------------------------+
```
> The order to add above parts to Vehcile matter. (The signal must flow down-ward)

### Vehicle class ([vehicle.py](https://github.com/enobufs/donkey/blob/2.5.1/donkeycar/vehicle.py))
Defines `Vehicle` class.
#### Methods
##### add(part, inputs=[], outputs=[], threaded=False, run_condition=None)
Add a part to the vehicle.
* part : list - instance of part
* inputs : list - channel names to get from memory, laster passed to part.run()
* outputs : boolean - channel names to save to memory, later passed to part.run()
* run_condition : boolean - if a part should be run at all.

##### start(rate_hz=10, max_loop_count=None)
Start vheicle's main drive loop.

##### update_parts()
Called by the main drive loop. Each call would loop over all parts.

##### stop()
Call `shutdown()` on all parts.

## Requirements to each Part
Each `part` must implement following methods:

### run(*args) or run_threaded(*args)
This is called periodically by the main drive loop.
The run(), run_threaded() methods must return outputs.

### shutdown()
This is called by `Vehicle#stop()`.


