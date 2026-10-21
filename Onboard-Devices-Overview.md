<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Onboard Devices Overview</span></h1><p><span>The </span><strong><span>WEMOS S3 MINI PRO</span></strong><span> contains several onboard devices that can be accessed and controlled directly from the ESP32-S3.</span></p><p><span>One of the main goals of this course is to study these devices individually, understand how they are connected to the microcontroller, and then combine them in larger applications.</span></p><div><hr></div><h2><span>1. Main Onboard Devices</span></h2>
Device | Main Purpose | GPIO / Interface | Communication
-- | -- | -- | --
RGB LED | Visual output and colour control | GPIO8, GPIO7 | GPIO
Push Button 1 | User input | GPIO0 | GPIO
Push Button 2 | User input | GPIO47 | GPIO
Push Button 3 | User input | GPIO48 | GPIO
Infrared LED | Infrared transmission | GPIO9 | GPIO
TFT Display | Text, graphics, images and UI | GPIO33, 34, 35, 36, 38, 40 | SPI
QMI8658C IMU | Acceleration and rotational motion sensing | I²C pins | I²C
USB | Programming and communication | USB interface | USB

<p><span>Each device will have its own detailed Wiki page as the course progresses.</span></p><div><hr></div><h2><span>2. RGB LED</span></h2><p><span>The onboard RGB LED is used in the first hardware exercises.</span></p><p><span>Main connections:</span></p><pre><code><span>RGB LED Data  -&gt; GPIO8
RGB LED Power -&gt; GPIO7</span></code></pre><p><span>The LED can be used to learn:</span></p><ul><li><p><span>Digital output</span></p></li><li><p><span>Colour control</span></p></li><li><p><span>Timing</span></p></li><li><p><span>Blinking patterns</span></p></li><li><p><span>Program loops</span></p></li><li><p><span>Functions</span></p></li><li><p><span>Basic animation effects</span></p></li></ul><p><span>More details will be covered in the </span><strong><span>RGB LED</span></strong><span> section.</span></p><div><hr></div><h2><span>3. Push Buttons</span></h2><p><span>The S3 MINI PRO contains three onboard push buttons.</span></p><pre><code><span>Button 1 -&gt; GPIO0
Button 2 -&gt; GPIO47
Button 3 -&gt; GPIO48</span></code></pre><p><span>The buttons are used to learn concepts such as:</span></p><ul><li><p><span>Digital input</span></p></li><li><p><span>Reading button states</span></p></li><li><p><span>Pull-up and pull-down logic</span></p></li><li><p><span>Button polling</span></p></li><li><p><span>Switch bouncing</span></p></li><li><p><span>Software debouncing</span></p></li><li><p><span>Interrupts</span></p></li><li><p><span>Controlling other devices using user input</span></p></li></ul><p><span>These concepts are covered in the </span><strong><span>Push Buttons and Switches</span></strong><span> section.</span></p><div><hr></div><h2><span>4. Infrared LED</span></h2><p><span>The onboard infrared LED is connected to:</span></p><pre><code><span>GPIO9</span></code></pre><p><span>The IR LED can be used to transmit infrared signals.</span></p><p><span>Possible topics include:</span></p><ul><li><p><span>Digital output</span></p></li><li><p><span>Pulse generation</span></p></li><li><p><span>Timing</span></p></li><li><p><span>Infrared communication</span></p></li><li><p><span>Signal transmission</span></p></li></ul><p><span>Further documentation will be added as the device is explored during the course.</span></p><div><hr></div><h2><span>5. TFT Display</span></h2><p><span>The S3 MINI PRO used in this course contains an onboard </span><strong><span>ST7789 TFT display</span></strong><span>.</span></p><p><span>The display has a resolution of:</span></p><pre><code><span>128 × 128 pixels</span></code></pre><p><span>Main connections include:</span></p><pre><code><span>Backlight -&gt; GPIO33
Reset     -&gt; GPIO34
CS        -&gt; GPIO35
DC        -&gt; GPIO36
MOSI      -&gt; GPIO38
SCK       -&gt; GPIO40</span></code></pre><p><span>The display communicates mainly through </span><strong><span>SPI</span></strong><span>.</span></p><p><span>The display section will cover:</span></p><ul><li><p><span>Driver initialization</span></p></li><li><p><span>Display orientation</span></p></li><li><p><span>Colours</span></p></li><li><p><span>Text</span></p></li><li><p><span>Fonts</span></p></li><li><p><span>Shapes</span></p></li><li><p><span>Images</span></p></li><li><p><span>JPG and PNG rendering</span></p></li><li><p><span>Slideshows</span></p></li><li><p><span>Animations</span></p></li><li><p><span>Button-controlled applications</span></p></li><li><p><span>Simple games such as Pong</span></p></li></ul><div><hr></div><h2><span>6. QMI8658C IMU</span></h2><p><span>The board contains a </span><strong><span>QMI8658C 6-axis IMU</span></strong><span>.</span></p><p><span>It combines:</span></p><ul><li><p><span>3-axis accelerometer</span></p></li><li><p><span>3-axis gyroscope</span></p></li></ul><p><span>The IMU communicates with the ESP32-S3 using </span><strong><span>I²C</span></strong><span>.</span></p><p><span>It can be used to study:</span></p><ul><li><p><span>Acceleration</span></p></li><li><p><span>Movement</span></p></li><li><p><span>Rotation</span></p></li><li><p><span>Orientation</span></p></li><li><p><span>Sensor data</span></p></li><li><p><span>I²C communication</span></p></li></ul><p><span>Detailed pin and programming information will be added when the IMU exercises begin.</span></p><div><hr></div><h2><span>7. Communication Methods</span></h2><p><span>The onboard devices do not all communicate with the ESP32-S3 in the same way.</span></p><h3><span>GPIO</span></h3><p><span>GPIO is used for simple digital input and output.</span></p><p><span>Examples:</span></p><pre><code><span>RGB LED
Push Buttons
IR LED</span></code></pre><h3><span>SPI</span></h3><p><span>SPI is used where faster communication is required.</span></p><p><span>Main example:</span></p><pre><code><span>ST7789 TFT Display</span></code></pre><h3><span>I²C</span></h3><p><span>I²C allows devices to communicate using a shared two-wire bus.</span></p><p><span>Main example:</span></p><pre><code><span>QMI8658C IMU</span></code></pre><div><hr></div><h2><span>8. Course Approach</span></h2><p><span>Each onboard device is studied separately before devices are combined.</span></p><p><span>The process is:</span></p><pre><code><span>Identify the Device
        ↓
Find the GPIO / Interface
        ↓
Understand the Connection
        ↓
Study the Driver or API
        ↓
Run</span></code></pre></body></html><!--EndFragment-->
</body>
</html>