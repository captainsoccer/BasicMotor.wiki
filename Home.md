# 🚀 MotorUtils

> _A toolkit for FRC teams to simplify and power up your motor control code_

---

## 🎯 Purpose

**MotorUtils** is a Java library designed **specifically for use in FIRST Robotics Competition (FRC) robot code**. Its primary goal is to provide FRC teams with reusable, reliable, and easy-to-understand utilities for controlling and managing motors within the unique context of FRC robotics.

- **Intended for Brushless Motors:**  
  Designed to work seamlessly with the brushless motors and motor controllers most commonly used in FRC, providing advanced control features tailored for these platforms.

> ⚠️ _This library is not intended for general robotics or industrial automation; it is focused on the needs, patterns, and hardware commonly encountered in FRC teams._

---

## 💡 Why MotorUtils?

- 🧩 **Simpler, more intuitive abstractions** for FRC motor control
- 🔄 **Seamless switching** between different motor types and controllers
- 🖥️ **Robust simulation control** for testing robot code without hardware
- 📊 **Built-in logging with Advantage Kit** for better debugging and analysis
- 🎛️ **Supports both on-motor and on-Rio PID controllers**
- 🔐 **Implements common FRC motor control patterns and safety checks**
- ✂️ **Reduces boilerplate** in robot projects
- 📝 **Improves code clarity and consistency** throughout the FRC season

---

## ✨ Key Features

- **Abstraction & Simplification:**  
  Streamlines motor control APIs, allowing teams to focus on _high-level control and control theory_ rather than low-level vendor APIs.

- **On-Rio PID Controller:**  
  Offers full control over every aspect of the control loop, with the flexibility to use external data sources.

- **Advanced Feedforward Control:**  
  Integrates advanced feedforward algorithms to enhance performance and accuracy in motor systems.

- **Motion Profiling on the Rio:**  
  Enables flexible and easy-to-use trajectory and movement planning _directly on the RoboRIO_.

- **Comprehensive Disable/Enable Handling:**  
  Ensures safe and predictable motor behavior during robot operation and field events.

- **Tuning Constants with NetworkTables:**  
  Supports _real-time adjustment_ of PID and control parameters via NetworkTables, making tuning fast and easy.

- **Simulation Control:**  
  Allows teams to develop and test robot code in simulation, reducing hardware dependency and speeding up iteration.


---

## 📚 Explore Further

Check out the rest of the wiki for:

- Guides and tutorials
- API references
- Example usage tailored to FRC development

---

> _Empowering FRC teams to focus on what matters: building and competing with great robots!_