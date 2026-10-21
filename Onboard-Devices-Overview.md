# Onboard Devices Overview

The **WEMOS S3 MINI PRO** contains several onboard devices that can be accessed and controlled directly from the ESP32-S3.

## 1. Main Onboard Devices

| Device | Main Purpose | GPIO / Interface | Communication |
|---|---|---|---|
| RGB LED | Visual output and colour control | GPIO8, GPIO7 | GPIO |
| Push Button 1 | User input | GPIO0 | GPIO |
| Push Button 2 | User input | GPIO47 | GPIO |
| Push Button 3 | User input | GPIO48 | GPIO |
| Infrared LED | Infrared transmission | GPIO9 | GPIO |
| TFT Display | Text, graphics, images and UI | GPIO33, 34, 35, 36, 38, 40 | SPI |
| QMI8658C IMU | Acceleration and rotational motion sensing | I²C pins | I²C |
| USB | Programming and communication | USB interface | USB |

## 2. RGB LED

```text
RGB LED Data  -> GPIO8
RGB LED Power -> GPIO7
```

## 3. Push Buttons

```text
Button 1 -> GPIO0
Button 2 -> GPIO47
Button 3 -> GPIO48
```

## 4. Infrared LED

```text
GPIO9
```

## 5. TFT Display

| Display Function | GPIO |
|---|---|
| Backlight | GPIO33 |
| Reset | GPIO34 |
| CS | GPIO35 |
| DC | GPIO36 |
| MOSI | GPIO38 |
| SCK | GPIO40 |

## 6. QMI8658C IMU

The board contains a **QMI8658C 6-axis IMU**.

It combines:

- 3-axis accelerometer
- 3-axis gyroscope

## 7. Communication Methods

### GPIO

Used for:

- RGB LED
- Push Buttons
- IR LED

### SPI

Used for:

- ST7789 TFT Display

### I²C

Used for:

- QMI8658C IMU

## 8. Course Approach

```text
Identify the Device
        ↓
Find the GPIO / Interface
        ↓
Understand the Connection
        ↓
Study the Driver or API
        ↓
Run the Example
        ↓
Understand the Code
        ↓
Modify the Program
        ↓
Test Different Behaviours
        ↓
Combine with Other Devices
```

## 9. Device Documentation Format

Each device page should include:

- Device name
- Purpose
- GPIO pins used
- Communication method
- Relevant schematic information
- Driver/library used
- Initialization
- Example program
- Explanation of the program
- Exercises completed
- Modifications attempted
- Problems encountered
- Solutions
- Lessons learned
