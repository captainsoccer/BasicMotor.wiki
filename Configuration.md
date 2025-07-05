# ✨ BasicMotorConfig

The `BasicMotorConfig` class is your all-in-one configuration hub for motor controllers. By bundling both essential and advanced settings, it ensures every motor in your system is initialized, tuned, and managed with ease and flexibility. Use this class for most general cases—when your needs get more complex, just extend it!

---

## 🎯 Purpose

- **Centralizes** all configuration options for a motor controller in a single, easy-to-use class.
- **Simplifies** initialization and management of motor controllers.
- **Supports** key features: PID, feedforward, safety constraints, motion profiling, and simulation.

---

## 🧩 Structure Overview

`BasicMotorConfig` is composed of several focused sub-configurations, each handling a specific facet of your motor setup:

---

### 1. ⚙️ `MotorConfig`

**What it does:**  
Captures the minimum info needed to identify and operate a motor.

**Key Fields:**  
- `id` – Motor controller CAN/ID.
- `name` – Friendly name for logs/dashboards.
- `gearRatio` – Motor-to-mechanism ratio.
- `unitConversion` – Convert default units (rotations) to meters/degrees/radians.
- `inverted` – Sets positive direction; default is counterclockwise (top-down view).
- `location` – Where PID runs (`roborio` or motor controller).
- `motorType` – Motor model (for simulation/torque calculations).

---

### 2. 🎛️ `PIDConfig`

**What it does:**  
Holds all PID gain values for closed-loop control.

**Key Fields:**  
- `kP`, `kI`, `kD` – Standard PID gains (in volts per control unit).
- `iZone` – Where the integral term is active.
- `iMaxAccum` – Max integral voltage.
- `tolerance` – Allowed error before considering “done.”

> ℹ️ *Want to learn more about PID? See the [Controller wiki page](../Controller).*

---

### 3. ➕ `FeedForwardConfig`

**What it does:**  
Defines feedforward parameters to improve control precision.

**Key Fields:**  
- `frictionFeedForward` – Offsets friction (volts).
- `setpointFeedForward` – Scales with setpoint (volts/unit).
- `simpleFeedForward` – Constant voltage (e.g., for elevators).
- `customFeedForward` – Custom function (e.g., gravity compensation).

> ℹ️ *More on feedforward? Check the [Controller wiki page](../Controller).*

---

### 4. 🚦 `ConstraintsConfig`

**What it does:**  
Adds safety and correctness by limiting outputs and movement.

**Key Fields:**  
- `constraintType` – `NONE`, `LIMITED`, or `CONTINUOUS`.
- `maxValue` / `minValue` – Position limits or wraparound.
- `maxOutput` / `minOutput` – Voltage output limits.
- `voltageDeadband` – Ignores low outputs to prevent jitter.

---

### 5. 🏁 `ProfileConfig`

**What it does:**  
Enables motion profiling for smooth, controlled moves.

**Key Fields:**  
- `maximumMeasurementVelocity` – Max speed for profiling.
- `maximumMeasurementAcceleration` – Max acceleration/jerk.

> ⚠️ *Motion profiling activates only if both values are set (not infinity)!*

---

### 6. 🧪 `SimulationConfig`

**What it does:**  
Stores parameters for simulating motor/system behavior.

> ⚠️ **Warning:** To find some of the values here (such as `kV` and `kA`), you can use external tools like SysID.

**Key Fields:**  
- `kV` – Voltage to velocity ratio. units **MUST** be in SI Units, i.e Volts per Radians Per Second or Meters Per Second.
- `kA` – Voltage to acceleration ratio. units **MUST** be in SI Units, i.e Volts per Radians per Second Squared or Meters Per Second Squared.
- `momentOfInertia` – System inertia (kg·m²).
- `positionStandardDeviation`, `velocityStandardDeviation` – Simulation noise.
- `elevatorSimConfig`, `armSimConfig` – Extra configs for elevators/arms.

---

### 7. 🛠️ Specific Motor Configs

Not all motors are the same—some handle features like current limits and external encoders in different ways. As a result, MotorUtils includes configuration options that are specific to each motor type.

For more information about configuring individual motor types, please refer to their respective wiki pages.

---

## 💡 Example Usage

```java
BasicMotorConfig config = new BasicMotorConfig();
config.motorConfig.id = 1;
config.motorConfig.name = "Elevator Motor";
config.motorConfig.gearRatio = 10.0;

// PID setup
config.pidConfig.kP = 0.5;
config.pidConfig.kI = 0.0;
config.pidConfig.kD = 0.05;

// Feedforward
config.feedForwardConfig.frictionFeedForward = 0.2;

// Constraints
config.constraintsConfig.constraintType = ControllerConstrains.ConstraintType.LIMITED;
config.constraintsConfig.maxValue = 100.0;
config.constraintsConfig.minValue = 0.0;

// Motion Profile
config.profileConfig.maximumMeasurementVelocity = 2.0;
config.profileConfig.maximumMeasurementAcceleration = 1.0;
```