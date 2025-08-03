# TalonFX Usage

This page explains how to use the `BasicTalonFX` class with the BasicMotor library. `BasicTalonFX` provides a wrapper around CTRE’s TalonFX motor controller with automatic logging, measurement handling, and sensor integration.

## Initialization

To create a TalonFX motor, you'll need to provide the following:

- PID gains (`ControllerGains`)
- CAN ID (`int`)
- Gear ratio (`double`)
- Unit conversion factor (`double`)
- Logging name (`String`)
- Controller location (`RIO` or `MOTOR`)

### Example on a simple constructor

```java

ControllerGains gains = new ControllerGains(0.1, 0.0, 0.0); // Example PID values

BasicTalonFX motor = new BasicTalonFX(
    gains,
    1,                 // CAN ID
    10.0,              // Gear ratio (e.g., 10:1 reduction)
    1.0,               // Unit conversion (e.g., 1 rotation = 1 unit)
    "Shooter Motor",   // Logging/debugging name
    MotorManager.ControllerLocation.MOTOR // PID runs on motor controller
);
```

## Advanced Configuration

For advanced use cases, `BasicTalonFXConfig` provides TalonFX-specific options such as setting the CAN bus name (for multi-bus systems like CANivore), enabling Field-Oriented Control (FOC) for precise torque control, waiting for all can bus signals, and customizing current limits.

You can configure detailed current limits on the TalonFX by directly assigning a `CurrentLimitsConfigs` object to the `currentLimitConfiguration` field of `BasicTalonFXConfig`. This gives you full control over stator and supply current behaviors as defined by the Phoenix 6 API.

### Example for a current limit configuration

```java
BasicTalonFXConfig config = new BasicTalonFXConfig();
config.id = 1;

config.currentLimitConfig.statorCurrentLimit = 70;         // Limits motor torque
config.currentLimitConfig.supplyCurrentLimit = 50;         // Limits battery draw
config.currentLimitConfig.lowerLimitTime = 1.0;            // Seconds before drop
config.currentLimitConfig.lowerCurrentLimit = 30;          // Reduced safe current
```

### CAN Bus, FOC, and Status Signal Waiting

#### canBusName

Use this field to specify a custom CAN bus name, such as `"canivore"`. This is required when your TalonFX is connected to a CANivore instead of the default `"rio"` bus.

```java
config.canBusName = "canivore";
```

#### enableFOC

Enables Field-Oriented Control (FOC) for smoother and more precise low-speed control.
Requires Phoenix Pro to be installed and licensed, otherwise it will be ignored.

```java
config.enableFOC = true;
```

#### waitForAllSignals

Enables the control loop to wait for all the status signals to arrive at the same time, this can increase accuracy and loop time.
This will only work if the motor is connected to a canivore with a valid phoenix pro license, otherwise it will significantly impact performance.

```java
config.waitForAllSignals = true;
```

## Using the motor's custom function

The Basic TalonFX class also offers setting some of the configuration parameters after the motor has been initialized.

### Current Limits:
The class uses the `setCurrentLimits(CurrentLimits limits)` function, If you give this function the CurrentLimitsTalonFX class it will use it properly.
This will set the output current limit to 70 Amps and the supply current limits to 45 Amps.

```java
talonFX.setCurrentLimits(new CurrentLimitsTalonFX(70, 45));
```

***


### CanBus and licensing configuration
```java
talonFX.enableFOC(true);
```
Does the same as `config.enableFOC = true;`.

***

```java
talonFX.enableTimeSync(true);
```
Does the same as `config.waitForAllSignals = true`.

***
### Use Remote/Fused CanCoder

The BasicTalonFX class offers setting a Can Coder as the motor's direct measurement source.
Using the following function will enable the motor to use the can Coder`s readings for the on-motor PID controller.
> The Can Coder must be initialized before and be on the same can bus chain.

#### Using The remote can Coder
Here, 6.75 Is the ratio between the motor's rotation and the can coders rotation, and the unit conversion is the wheel`s diameter times pi (converting to meters).

```java
talonFX.useRemoteCanCoder(canCoder, 6.75, 2 * Math.PI * wheelRadiusMeters);
```

#### Using the Fused can Coder
To use a remote canCoder both the motor and canCoder must be licensed with phoenix pro.
Here, 6.75 Is the ratio between the motor's rotation and the can coders rotation, and the unit conversion is the wheel`s diameter times pi (converting to meters).

```java
talonFX.useFusedCanCoder(canCoder, 6.75, 2 * Math.PI * wheelRadiusMeters);
```