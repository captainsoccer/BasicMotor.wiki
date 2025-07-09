## 🏗️ Constructors

The `BasicMotor` class provides two main constructors for flexible initialization:

- **Constructor with Configuration Object:**  
  One constructor accepts a `BasicMotorConfig` configuration object. This allows you to initialize the motor using a comprehensive set of parameters, including controller gains, hardware settings, and other advanced options. Using this constructor is the preferred way when you want to leverage the full capabilities of the motor and ensure all relevant settings are applied.

- **Minimal Constructor:**  
  The other constructor only requires the essential parameters: controller gains, a name for the motor, and the controller location. This is useful when you only need the bare minimum for the motor to function and don't require advanced configuration.

> **Note:**  
> The actual usage and implementation of constructors is up to the derived class. Each subclass of `BasicMotor` should decide which constructor(s) to expose and how to handle initialization based on its specific requirements.

---

## 📏 Measurements Handling

The `BasicMotor` class provides flexible measurement handling, allowing you to select which sensor or feedback source is used for PID control. This is especially useful for advanced setups where you may want to use an external encoder or other sensor for closed-loop control.

> **Note:** Setting alternate measurements is only applicable when PID control is running on the RIO.

- **setMeasurements**  
  Use this function to select a different measurement source for the motor, such as an external encoder or sensor. When called, the motor will use the provided measurement source for feedback in closed-loop (PID) control, instead of the default integrated sensor. This functionality is relevant only when the PID loop is managed by the RIO (not by a built-in controller on the motor hardware).

- **setDefaultMeasurements**  
  Call this to reset the measurement source to the motor’s default (typically the internal encoder or sensor). This is useful if you previously switched to an external measurement and want to revert to the standard setup.

- **getMeasurements**  
  Returns the current `Measurements` object in use—either the default or the one set via `setMeasurements`. This allows you to inspect or utilize the current feedback source being used for control and logging.

> **Note:** Some specific motor controllers do support using external measurements for on-motor PID control. Please check the specific motor's wiki page for details and instructions regarding external measurement support on your hardware.

---

## 🎮 Setting Controls

The `BasicMotor` class provides several ways to control the motor’s output, allowing you to select the method best suited for your application:

- **setReference()**  
  This function is the primary interface for commanding the motor in various control modes. It can be used for closed-loop control (such as position or velocity with PID), as well as open-loop modes (such as percent output or voltage), depending on the control mode you specify. The flexibility of `setReference()` allows you to unify control logic for different scenarios under one method.

- **setVoltage()**  
  Directly applies a specified voltage to the motor. This offers low-level, open-loop control and is typically used when you want to bypass closed-loop feedback and manually control the motor output.

- **setPercentOutput()**  
  Sets the motor output as a percentage of its maximum possible output, ranging from -1 (full reverse) to 1 (full forward). This is another form of open-loop control and is useful for simple, proportional commands.

- **stopMotor()**  
  Immediately stops the motor’s output. Equivalent to setting the voltage or percent output to 0.

- **followMotor()**  
  Makes this motor follow another motor of the same type. When following, this motor will mirror the commands given to the leader, and its own PID control and measurement logging are disabled. This is used when two motors are physically connected to the same mechanism.

- **stopFollowing()**  
  Stops this motor from following another motor. After calling `stopFollowing()`, the motor will resume independent operation, re-enabling its own PID control and measurement logging. Use this if you need to break synchronization and control the motor individually again.

---

## ⚙️ Motor Settings

The `BasicMotor` class provides several configurable settings to help you adapt motor behavior to your application’s needs:

- **Idle Mode**  
  Many motor controllers support different idle modes, such as "brake" (actively resists motion when no power is applied) and "coast" (allows free spinning). You can configure the idle mode to best suit your mechanism's requirements.

- **Inverted**  
  The default positive direction of the motor is counter-clockwise (looking from the top of the motor to the shaft). You can change the direction with this function: `false` for default, `true` for clockwise positive.

- **Current Limits**  
  To protect your hardware, you can set current limits on the motor. Using the `setCurrentLimits()` method, you can specify the maximum allowable current draw, helping to prevent damage from stalls, excessive loads, or electrical faults. The `currentLimits` object is based on the TalonFX motor controller. For better current limiting, check out the motor-specific current limiting in their wiki page.

- **Reset Encoder**  
  The `resetEncoder()` function allows you to reset the encoder’s position to a specific value, usually zero. This is valuable for re-zeroing mechanisms at known positions (such as at the start of a match or after a homing routine) to ensure accurate position tracking. This also resets the I accumulation of the PID Controller and the motion profile if present.

---

## 📊 Reading State and Feedback

The `BasicMotor` class provides several functions to access the current state and feedback from the motor. These are essential for monitoring motion, implementing control logic, and verifying the behavior of your mechanisms:

- **getPosition()**  
  Returns the current position of the motor. Default units are rotations, and this value is affected by the gear ratio and unit conversion set by the user. The default source of this value is the motor's internal encoder.

- **getVelocity()**  
  Returns the current velocity (speed) of the motor. Default units are Hz (rotations per second), and this value is affected by the gear ratio and unit conversion set by the user.

- **atSetpoint()**  
  Indicates whether the motor is currently at the requested setpoint. This is useful for closed-loop control, allowing you to check if the motor has reached and stabilized at the target value within an acceptable tolerance.

- **atGoal()**  
  Similar to `atSetpoint()`, this function reports whether the motor has reached its goal or target, but may be used in more complex motion profiling where the "goal" could be defined by a sequence or profile rather than a single setpoint.

- **getMeasurement()**  
  Retrieves the latest measurement, including the position, velocity, and acceleration of the motor.