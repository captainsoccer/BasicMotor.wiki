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

### Example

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

### Example

```java
BasicTalonFXConfig config = new BasicTalonFXConfig();
config.id = 1;

config.currentLimitConfig.statorCurrentLimit = 70;         // Limits motor torque
config.currentLimitConfig.supplyCurrentLimit = 50;         // Limits battery draw
config.currentLimitConfig.lowerLimitTime = 1.0;            // Seconds before drop
config.currentLimitConfig.lowerCurrentLimit = 30;          // Reduced safe current
```