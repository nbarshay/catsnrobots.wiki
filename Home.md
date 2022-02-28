# Type: MyMotor

## Construction:

`<object name> = MyMotor('<port>')`

Example:

`motor_1 = MyMotor('A')`


## Functions:

### `rotate_to(<angle>, <direction>, <speed>)`
Rotate motor to point at a particular angle.  A _blocking_ function.

* degrees -- integer -- angle in degrees, measured clockwise from where the circles line up
* direction -- integer -- default: 0 -- 0 makes take the shortest path, 1 means always rotate clockwise, -1 means always rotate counterclockwise
* speed -- integer -- default: 30 -- how fast to go there, from 0 to 100.

Examples:
* `motor_1.rotate_to(90)`
* `motor_1.rotate_to(180, 1, 100)` -- turn around backward going clockwise and as fast as possible

### `rotate(speed)`
Start the motor rotating at the specified speed.  A _non-blocking_ function.

* speed -- integer -- positive for clockwise, negative for counterclockwise, from -100 to 100.

# Type: Timer

## Construction

`<object name> = Timer()`

Example:

`timer = Timer()` 

## Functions

### wait_for_seconds(seconds):
Don't do anything for the specified number of seconds.  A _blocking_ function.
