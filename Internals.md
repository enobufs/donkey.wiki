## Class Diagram
### manage.py
```
+------------+
| v: Vehicle |
+------------+
      ^
add() |         +---------------------+
      +---------+ clock:Timestamp     |
      |         +---------------------+
      |         +---------------------+
      +---------+ cam:PiCamera        |
      |         +---------------------+
      |         +-----------------------------+
      +---------+ contoller:JoystickContrller |
      |         +-----------------------------+
      |         +----------------------------+
      +---------+ plot_condition_part:Lambda |
      |         +----------------------------+
      |         +---------------------+
      +---------+ kl:KerasCategorical |
      |         +---------------------+
      |         +-------------------------+
      +---------+ drive_mode_part:Labmbda |
      |         +-------------------------+
      |         +----------------------+
      +---------+ steering:PWMSteering |
      |         +----------------------+
      |         +----------------------+
      +---------+ throttle:PWMThrottle |
      |         +----------------------+
      |         +---------------------+
      +---------+ tub:TubWriter       |
                +---------------------+
```

### vehicle.py
Defines `Vehicle` class.
#### Methods
##### add(part, inputs=[], outputs=[], threaded=False, run_condition=None)
Add a part to the vehicle.
* part - instance of part
* inputs - channel names to get from memory, laster passed to part.run()
* outputs - channel names to save to memory, later passed to part.run()

##### start()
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


