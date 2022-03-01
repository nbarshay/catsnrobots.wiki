# Type: MyMotor

## Construction:

`<object name> = MyMotor('<port>')`

Example:

`motor_1 = MyMotor('A')` -- Make an object called motor_1 which must be plugged into port A


## Functions:

### `rotate_to(<angle>, <direction>, <speed>)`
Rotate motor to point at a particular angle.  A _blocking_ function.

Arguments:
* `degrees` -- integer -- angle in degrees, measured clockwise from where the circles line up
* `direction` -- integer -- default: 0 -- 1 means always rotate clockwise, -1 means always rotate counterclockwise, 0 means go whichever way seems fastest
* `speed` -- integer -- default: 30 -- how fast to go there, from 0 to 100.

Examples:
* `motor_1.rotate_to(90)` -- turn to 3 o'clock (taking the fastest direction at speed 30 -- because of defaults values!)
* `motor_1.rotate_to(180, 1, 100)` -- turn around backward going clockwise and as fast as possible

### `rotate(speed)`
Start the motor rotating at the specified speed.  A _non-blocking_ function.

Arguemnts:
* `speed` -- integer -- negative for counterclockwise, positive for clockwise, anything between -100 to 100.  0 is halfway between and so means stop.

Examples:
* `motor_1.rotate(25)` -- make the motor start rotating at a quarter speed clockwise
* `motor_1.rotate(0)` -- make the motor stop spinning
* `motor_1.rotate(-100)` -- make the motor start rotating at full speed countercockwise

# Type: MyTimer

## Construction

`<object name> = MyTimer()`

Example:

`timer = MyTimer()` 

## Functions

### wait_for_seconds(<seconds>):
Don't do anything for the specified number of seconds.  A _blocking_ function.

Arguments:
* `seconds` -- float -- number of seconds to not do anything

Examples:
* `timer.wait_for_seconds(5)`
* `timer.wait_for_seconds(0.5)` -- because seconds is a float, we can also use decimals as arguments
