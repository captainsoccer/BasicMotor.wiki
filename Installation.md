# Installation

Welcome to the **MotorUtils** installation guide! Follow the instructions below to get started.

---

## Prerequisites

Before installing MotorUtils, make sure the following required libraries are installed in your project:

- [**Advantage Kit**](https://docs.advantagekit.org/getting-started/installation)  
- [**Phoenix 6 Library (CTRE)**](https://v6.docs.ctr-electronics.com/en/stable/docs/installation/installation-frc.html)  
- [**REVLib (REV Robotics)**](https://docs.revrobotics.com/revlib/install)  

These dependencies are necessary for MotorUtils to function correctly. Please follow each library’s official documentation for installation instructions if you haven’t already added them to your project.

---

## Installing MotorUtils

MotorUtils can be added to your robot project by using either the WPILib Vendor Library Installer or Gradle.

### Option 1: WPILib Vendor Library Installer

1. **Get the Vendor JSON:**  
   Copy the vendor library json file: 
```https://captainsoccer.github.io/MotorUtils/BasicMotor.json```

2. **Install in WPILib:**  
   - Open your WPILib project.
   - Navigate to `Tools > Manage Vendor Libraries > Install New Library (online)`.
   - Paste the Vendor JSON URL you copied and follow the prompts to complete installation.

---

### Option 2: Installing with Gradle (use when using Intellji or another code editor)

1. **Download the Vendor JSON:**  
   Go to the [Releases page](https://github.com/captainsoccer/MotorUtils/releases) of MotorUtils and download the latest `MotorUtils.json` vendor file.
2. **Move the Vendor JSON:**
   Move or copy the vendor JSON to the vendordep folder in the root of your robot project.
