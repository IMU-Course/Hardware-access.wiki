<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>S3 MINI PRO Board Overview</span></h1><p><span>The main development board used throughout the course is the </span><strong><span>WEMOS S3 MINI PRO</span></strong><span>.</span></p><p><span>It is a compact development board based on the </span><strong><span>ESP32-S3FH4R2</span></strong><span> microcontroller and combines the ESP32-S3 with several onboard devices, including a TFT display, IMU, RGB LED, infrared LED and push buttons.</span></p><div><hr></div><h2><span>1. Main Features</span></h2><p><span>The S3 MINI PRO includes:</span></p><ul><li><p><span>ESP32-S3FH4R2 microcontroller</span></p></li><li><p><span>2.4 GHz Wi-Fi</span></p></li><li><p><span>Bluetooth Low Energy</span></p></li><li><p><span>4 MB Flash</span></p></li><li><p><span>2 MB PSRAM</span></p></li><li><p><span>0.85-inch 128 × 128 TFT display</span></p></li><li><p><span>ST7789 or GC9A01 display variants</span></p></li><li><p><span>QMI8658C 6-axis IMU</span></p></li><li><p><span>12 digital I/O pins</span></p></li><li><p><span>3 onboard push buttons</span></p></li><li><p><span>1 onboard RGB LED</span></p></li><li><p><span>1 onboard infrared LED</span></p></li><li><p><span>ADC</span></p></li><li><p><span>DAC</span></p></li><li><p><span>I²C</span></p></li><li><p><span>SPI</span></p></li><li><p><span>UART</span></p></li><li><p><span>USB OTG</span></p></li><li><p><span>MicroPython support</span></p></li><li><p><span>Arduino support</span></p></li><li><p><span>ESP-IDF support</span></p></li></ul><p><span>The default firmware supplied for the board is MicroPython.</span></p><div><hr></div><h2><span>2. Technical Specifications</span></h2>
Specification | Value
-- | --
Microcontroller | ESP32-S3FH4R2
Operating Voltage | 3.3 V
Clock Speed | Up to 240 MHz
Flash | 4 MB
PSRAM | 2 MB
Digital I/O | 12
Display | 0.85-inch TFT
Display Resolution | 128 × 128 pixels
IMU | QMI8658C 6D MEMS IMU
Wireless | 2.4 GHz Wi-Fi + Bluetooth LE
Size | 34.3 × 25.4 mm
Weight | Approximately 5 g

<p><span>Understanding which communication method each device uses is an important part of the course.</span></p><div><hr></div><h2><span>6. ESP32-S3 Microcontroller</span></h2><p><span>At the centre of the board is the ESP32-S3.</span></p><p><span>It provides the processing capability required to:</span></p><ul><li><p><span>Run MicroPython</span></p></li><li><p><span>Read digital inputs</span></p></li><li><p><span>Control outputs</span></p></li><li><p><span>Communicate with sensors</span></p></li><li><p><span>Drive the TFT display</span></p></li><li><p><span>Use Wi-Fi and Bluetooth</span></p></li><li><p><span>Run interactive applications</span></p></li><li><p><span>Combine multiple devices in a single project</span></p></li></ul><p><span>This makes the S3 MINI PRO suitable for learning embedded systems, IoT and hardware/software integration.</span></p><div><hr></div><h2><span>7. Board Variants</span></h2><p><span>The S3 MINI PRO is available with different TFT controllers.</span></p><p><span>The WEMOS MicroPython repository includes board definitions such as:</span></p><pre><code><span>LOLIN_S3_MINI_PRO_ST7789</span></code></pre><p><span>and:</span></p><pre><code><span>LOLIN_S3_MINI_PRO_GC9A01</span></code></pre><p><span>It is therefore important to identify the display version before selecting drivers or compiling firmware.</span></p><p><span>For this course, the board configuration used is:</span></p><pre><code><span>LOLIN_S3_MINI_PRO_ST7789</span></code></pre><div><hr></div><h2><span>8. Documentation Used During the Course</span></h2><p><span>Important references for the board include:</span></p><ul><li><p><span>Official WEMOS S3 MINI PRO documentation</span></p></li><li><p><span>S3 MINI PRO schematic</span></p></li><li><p><span>ESP32-S3 datasheet</span></p></li><li><p><span>WEMOS MicroPython repository</span></p></li><li><p><span>MicroPython examples</span></p></li><li><p><span>ST7789 driver documentation</span></p></li></ul><p><span>These references should be consulted whenever a device, GPIO assignment or hardware connection is being studied.</span></p><div><hr></div><h2><span>9. Course Approach</span></h2><p><span>The board will not be treated as one complete system immediately.</span></p><p><span>Instead, the course follows a gradual approach:</span></p><pre><code><span>Understand the Board
        │
        ▼
Study Individual Devices
        │
        ├── LEDs
        ├── Buttons
        ├── Display
        ├── IMU
        └── Other Peripherals
                │
                ▼
       Understand the Drivers
                │
                ▼
        Complete Exercises
                │
                ▼
       Modify the Examples
                │
                ▼
      Combine Multiple Devices
                │
                ▼
        Larger Applications</span></code></pre><p><span>This makes it easier to understand how each onboard component works before combining them into more complex programs.</span></p></body></html><!--EndFragment-->
</body>
</html>