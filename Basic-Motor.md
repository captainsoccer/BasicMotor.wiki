# ✨ BasicMotor Class

Welcome to the heart of the MotorUtils library: the `BasicMotor` class!  
Whether you're building a simple drive or an advanced mechanism, this is where it all begins.

---

## 🏗️ Foundation for Every Motor

The BasicMotor class is the parent class of each implementation of different motors.
It holds the essentials such as: measurement sources, motor controller (pid, constraints and more) and the periodic functions.
use this class when stating the type of your motor for easier abstraction between motors.
The BasicMotor class offers the following features: 

- A simple interface
- Support for simple configuration class
- Support for using external measurement sources
- Multi threading for automatic sensor data retrieving and updating.
-   
- Effortless reference setting for advanced control  

The motor controller you are using doesn't exist? check the [making your own motor wiki page](https://github.com/captainsoccer/MotorUtils/wiki/Making-Your-Own-Motor-Class)

---

## ⚙️ Effortless Configuration with Config Class

Using the configuration class you can initialize every aspect of the motor using only the constructor.

> 💡 **Tip:** Store your configuration in a constants file for the best coding practices.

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
- Use the `setConrol()` function, which forwards the command to the controller
- if using a open loop control method, use `setVoltage()` or `setPrecentOutput()` to make your code more simpler.

To learn more about reference types, check the [Controller Wiki](link-to-controller-wiki) page.

**Example: Setting Output Voltage**
```java
public void setVoltage(double volts) {
    flyWheelMotor.setReference(volts, RequestType.VOLTAGE);
}