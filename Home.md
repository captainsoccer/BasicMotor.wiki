# 🛠️ BasicMotor
> ⚠️ **This wiki is still in progress. Information may be incomplete or subject to change.**

Welcome to **BasicMotor** - a lightweight, beginner-friendly Java library for working with **brushless motors** in the **FIRST Robotics Competition (FRC)**. Whether you're building a test robot or simplifying your drivetrain code, BasicMotor helps you control motors with clean, readable syntax and minimal setup.

## What is BasicMotor?

`BasicMotor` is designed to simplify motor control in FRC robot code. It wraps a few of the most common **brushless motor controllers** under a unified, intuitive interface - helping teams reduce boilerplate and focus on behavior. It's great for prototyping, demos, training, and test bots, and helps teams avoid getting locked into complex vendor-specific APIs.

## Why Use BasicMotor?

- Provides a clean and consistent API that's easy to learn and teach  
- Allows switching between TalonFX, Spark MAX, and Spark Flex with minimal code changes  
- Automatically logs key data to [AdvantageKit](https://docs.advantagekit.org/) with no extra setup  
- Uses multithreading for improved performance and synchronized data updates  
- Supports simulation motors for easier testing without hardware

## Supported Motor Controllers

BasicMotor currently supports the following **brushless motor controllers**:

- Talon FX (CTRE Phoenix 6)  
- Spark MAX (REV Robotics)  
- Spark Flex (REV Robotics)

> Support for additional brushless controllers may be added in future versions.
> If you’d like to add support for a different motor controller, see the [Implementing Your Own Controller](Implementing-Your-Own-Controller) guide or open an issue with your request.

## Installation

Before installing **BasicMotor**, you must install the following dependencies:

- [AdvantageKit](https://docs.advantagekit.org/getting-started/installation)  
- [CTRE Phoenix 6](https://pro.docs.ctr-electronics.com/en/latest/docs/installation/installation-frc.html)  
- [REVLib](https://docs.revrobotics.com/revlib/install#c++-and-java-installation)

Once those are installed, add BasicMotor using the steps below:

1. In **VS Code**, open the command palette (`Ctrl+Shift+P` or `Cmd+Shift+P`) and select:

`WPILib: Manage Vendor Libraries → Install new library (online)`


2. Paste this URL into the dialog:

`https://captainsoccer.github.io/BasicMotor/BasicMotor.json`


3. Click OK. The library will be added to your project and automatically managed by Gradle.

4. Add the following code to your `robotPeriodic()` In Robot.java:
```java
 @Override
  public void robotPeriodic() {
    CommandScheduler.getInstance().run();
    MotorManager.getInstance().periodic();
  }
```
> The motor manger should be run after the command scheduler, not before.

## Example Projects

The following example projects demonstrate how to use BasicMotor in real robot subsystems:

- **`swerve_example`** – Implements a swerve drive using BasicMotor for each module  
- **`tank_example`** – A classic tank drive robot with two sides powered by BasicMotor  
- **`flywheel_example`** – A flywheel shooter controlled and logged via BasicMotor

> Visit the [Examples](https://github.com/captainsoccer/BasicMotor/wiki/Example-Projects) page for full code and setup instructions.

## Next Steps

To learn how to create and configure motors in your robot code, head over to the [Usage](https://github.com/captainsoccer/BasicMotor/wiki/Usage) page for setup instructions, code examples, and best practices.