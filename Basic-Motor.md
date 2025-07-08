# ✨ BasicMotor Class

Welcome to the heart of the MotorUtils library: the `BasicMotor` class!  
Whether you're building a simple drive or an advanced mechanism, this is where it all begins.

---

## 🏗️ Foundation for Every Motor

The `BasicMotor` class is the cornerstone for all motor types in MotorUtils. By inheriting from this flexible and extensible base, every motor in your project gains:

- A consistent and robust interface  
- Out-of-the-box support for configuration management  
- Built-in sensor and measurement handling  
- Effortless reference setting for advanced control  

Building your own motor type? Extend `BasicMotor` and unlock a world of possibilities!

---

## ⚙️ Effortless Configuration with Config Class

One line of code = one powerful motor.  
With support for a configuration class, you can separate your setup from your logic—keeping your code clean and maintainable.

> 💡 **Tip:** Store your configuration in a dedicated file or class for maximum reusability.

**Example: Instantiating a Motor with External Configuration**
```java
private final BasicMotor flyWheelMotor;

public FlyWheel() {
    flyWheelMotor = new BasicTalonFX(FlyWheelConstants.config);
}
```

Need more info? Check out the [Configuration Class](https://github.com/captainsoccer/MotorUtils/wiki/link-to-config-class-wiki) wiki page.

---

## 🎮 Command Your Motor

You can command your `BasicMotor` in two main ways:

- Directly access the controller using `getController()`
- Use the `setReference()` function, which forwards the command to the controller
- if using a dumb control method, use `setVoltage()` or `setPrecentOutput()` to make your code more readable

To learn more about reference types, check the [Controller Wiki](link-to-controller-wiki) page.

**Example: Setting Output Voltage**
```java
public void setVoltage(double volts) {
    flyWheelMotor.setReference(volts, RequestType.VOLTAGE);
}