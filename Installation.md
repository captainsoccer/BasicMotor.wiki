# 🚀 MotorUtils Installation Guide

Welcome to the **MotorUtils** installation guide! Whether you're prepping for your next robotics challenge or expanding your team's capabilities, you'll find everything you need here to get started quickly and confidently. Let’s dive in! 🤖

---

## ⚙️ Prerequisites

Before installing MotorUtils, make sure you have the following libraries already set up in your project:

- [**Advantage Kit**](https://docs.advantagekit.org/getting-started/installation)
- [**Phoenix 6 Library (CTRE)**](https://v6.docs.ctr-electronics.com/en/stable/docs/installation/installation-frc.html)
- [**REVLib (REV Robotics)**](https://docs.revrobotics.com/revlib/install)

> **Heads up!**  
> These libraries are essential for MotorUtils to function. Please follow each library’s official documentation to complete their installation first.

---

## 📦 Installing MotorUtils

You can add MotorUtils to your robot project using the WPILib Vendor Library Installer (online) or by manually downloading and adding the vendor JSON.

---

### 🟢 Option 1: WPILib Vendor Library Installer (Online)

1. **Get the Vendor JSON:**  
   Go to the [MotorUtils GitHub Pages site](https://captainsoccer.github.io/MotorUtils/BasicMotor.json) and copy the Vendor JSON URL.

2. **Install in WPILib:**  
   - Open your WPILib project.
   - Go to `Tools > Manage Vendor Libraries > Install New Library (online)`.
   - Paste the Vendor JSON URL and follow the prompts.

---

### 🟠 Option 2: Manual Vendor JSON Download

1. **Download the Vendor JSON:**  
   - Visit the [MotorUtils Releases page](https://github.com/captainsoccer/MotorUtils/releases).
   - Download the latest `MotorUtils.json` vendor file from the release assets.

2. **Add the Vendor JSON to Your Project:**  
   - Locate the `vendordeps` folder in the root of your WPILib project.  
   - Drag and drop (or copy) the downloaded `MotorUtils.json` file into the `vendordeps` folder.

3. **Reload or Refresh Your Project:**  
   - Most IDEs (like VS Code) will automatically detect the new vendordep, but you may need to reload your project or restart your IDE to finish the installation.

---

### 🔧 Post Installation

To ensure MotorUtils works its magic, you’ll need to call its periodic update method in your robot’s main loop. Don’t worry—it’s super easy!

**In your `Robot.java`, add the following inside your already-existing `robotPeriodic()` method, right after the `CommandScheduler.getInstance().run();` line:**

```java
@Override
public void robotPeriodic() {
    CommandScheduler.getInstance().run();
    MotorManager.getInstance().periodic();
}
```

---

## 🌟 Helpful Tips

- **Stay up to date:** Always use the latest vendor JSON link from the [MotorUtils GitHub Pages](https://captainsoccer.github.io/MotorUtils/BasicMotor.json).
- **Need help?** If you run into issues, open an [issue](https://github.com/captainsoccer/MotorUtils/issues) or check our [Troubleshooting](./Troubleshooting) wiki page.
- **Feedback welcome!** Contributions and suggestions are encouraged—let’s make MotorUtils awesome together!

---

Happy coding, and best of luck with your robot! 🏆