# Usage

The BasicMotor library simplifies working with brushless motor controllers in FRC by providing a unified interface and built-in logging. This page explains how to create and use motors using either a quick-start constructor or a configuration-based approach.

Each motor type supported by the library — such as TalonFX, Spark MAX, and Spark Flex — has its own specific constructor and configuration class. These are designed to expose relevant features while keeping your code clean and consistent.

For detailed usage and configuration instructions, see the motor-specific guides below:

- [TalonFX](https://github.com/captainsoccer/BasicMotor/wiki/Usage-TalonFX)
- [Spark MAX and Flex](SparkMAX-Usage)

## Configuration

In addition to quick-start constructors, BasicMotor allows you to fully customize motor behavior through the `BasicMotorConfig` class. This modular configuration system is designed to be flexible and readable, with multiple grouped configuration blocks:

- `motorConfig`: for hardware setup like ID, inversion, brake mode, gear ratio and more
- `pidConfig`: for closed-loop control gains  (PID)
- `feedForwardConfig`: for tuning velocity/acceleration feedforward behavior
- `constraintsConfig`: for limiting the motor like soft limtis, output limits and more
- `profileConfig`: for setting a motion profile for the motor

Each of these is optional — you can provide only the parts you need.

---

### `motorConfig` – Basic configuration

Defines core motor parameters, including:

- `id`: CAN ID of the motor  
- `inverted`: Whether motor output is inverted  (default positive direction is counter clockwise)
- `idleMode`: the mode the motor is when not doing anything (brake or coast)
- `controllerLocation`: The location of the pid controller (on the motor controller it self or the robo rio)
- `gearRatio`: The ratio between the motor's rotation to the mechanisms rotation
- `unitConversion`: The unit conversion of the motor, it's rotations will be multiplied by this value to achieve the desired units.
- `motorType`: The type and number of motors that is connected to the motor controller (uses the DCMotor class).

---

### `pidConfig` – PID Gains

Controls the motor’s closed-loop behavior:

- `kp`: Proportional gain (in volts per unit of control)
- `ki`: Integral gain (in volts per unit of control per second)
- `kd`: Derivative gain (in volts second per unit of control)
- `tolerance`: Acceptable error range (used for "at setpoint" checks) (unit of control)
- `i_zone`: The error range (in units of control) within which the integral term is active
- `i_maxAccum`: Maximum value the integral accumulator is allowed to reach (in volts)

> Unit of control is defined by the closed loop mode (postion or velocity) and the unit conversion.
> 💡 Use `i_zone` and `i_maxAccum` to prevent integral windup in steady-state errors.


---

### `feedForwardConfig` – Feedforward Tuning

Used when combining closed-loop control with a feedforward model:

- `simpleFeedForward`: A voltage feed forward that is always added to the motor output (volts)
- `frictionFeedForward`: A voltage feed forward that is always added in the direction of travel (volts)
- `setpointFeedForward`: A feed forward that is multiplied by the setpoint of the closed loop controller to get the voltage to add, usually used when using a velocity closed loop (volts per unit of control)
- `customFeedForward`: A function that the user creates that takes the setpoint of the closed loop controller and returns the voltage to apply (input is units of control output is volts)

---

### `constraintsConfig` – Motor constraints

Used when the motor has hard limits, need to limits it's power output and more.

- `constraintType`: The type of constraint to apply. Can be None, Limited (soft limits) or continuous (circle wrap around).
- `maxValue`: The max value of the constraint, if using soft limits this will be the max position of the motor, if using continuous it will be the highest number it will reach before going back to the min Value (position units)
- `minValue`: The min value of the constraint, if using soft limits this will be the min position of the motor, if using continuous it will be the smallest number it will reach before rounding back to the max value (can be negative) (position units)
- `maxOutput`: The maximum output of the motor (in volts)
- `minOutput`: The minimum (smallest) output of the motor (in volts) (will be negative).
- `voltageDeadband`: The minimum absolute voltage the motor needs to apply, if the absolute value is below this value, the motor will not output any force (in volts)

---

### `profileConfig` – Motion profiling

This config will enable motion profiling for the motor, useful for getting smoother movement out of the motor.

- `maximumMeasurementVelocity`: The maximum velocity of the control mode, this will limit the rate of change of the control mode.
If using position control, this will be the cruise velocity of the motor (max velocity while getting to the target position).
- `maximumMeasurementAcceleration`: The maximum acceleration of the control mode, this will limit the second order rate of change of the control mode. If using position control this will be the maximum acceleration of the motor.

When using Velocity control mode, the max velocity will be acceleration and the max acceleration will be jerk.

---

### The `simulationConfig` is covered in the [Simulation wiki page](https://github.com/captainsoccer/BasicMotor/).

