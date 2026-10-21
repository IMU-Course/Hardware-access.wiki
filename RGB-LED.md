<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>RGB LED</span></h1><p><span>The WEMOS S3 MINI PRO includes an onboard </span><strong><span>RGB LED</span></strong><span> that can display different colours by controlling its red, green and blue components.</span></p><p><span>According to the WEMOS documentation, the RGB LED uses:</span></p><ul><li><p><strong><span>GPIO8</span></strong><span> for RGB LED data</span></p></li><li><p><strong><span>GPIO7</span></strong><span> for RGB LED power control</span></p></li></ul><div><hr></div><h2><span>1. Purpose of the RGB LED</span></h2><p><span>The RGB LED is used in the course to introduce basic hardware control with MicroPython.</span></p><p><span>It is useful for learning:</span></p><ul><li><p><span>Digital output</span></p></li><li><p><span>GPIO control</span></p></li><li><p><span>RGB colour values</span></p></li><li><p><span>Delays and timing</span></p></li><li><p><span>Loops</span></p></li><li><p><span>Functions</span></p></li><li><p><span>Program structure</span></p></li><li><p><span>Hardware initialization</span></p></li><li><p><span>Modifying example programs</span></p></li></ul><div><hr></div><h2><span>2. Hardware Connection</span></h2><p><span>The RGB LED is already built into the S3 MINI PRO board, so no external wiring is required.</span></p><p><span>Its main connections are:</span></p>
Function | GPIO
-- | --
RGB LED Data | GPIO8
RGB LED Power | GPIO7

<p><span>The power pin must be enabled before the LED can operate.</span></p><p><span>A simplified representation is:</span></p><pre><code><span>ESP32-S3
   │
   ├── GPIO7  ───► RGB LED Power
   │
   └── GPIO8  ───► RGB LED Data</span></code></pre><div><hr></div><h2><span>3. Controlling the RGB LED</span></h2><p><span>The WEMOS MicroPython environment provides support for the RGB LED through the board helper module.</span></p><p><span>A typical program begins by importing:</span></p><pre><code><span>import s3minipro
from machine import Pin</span></code></pre><p><span>The power line can then be enabled:</span></p><pre><code><span>power = Pin(s3minipro.RGB_POWER, Pin.OUT, value=1)</span></code></pre><p><span>After power is enabled, colours can be sent to the LED.</span></p><p><span>Example:</span></p><pre><code><span>s3minipro.rgb_led(255, 0, 0)</span></code></pre><p><span>This produces red.</span></p><p><span>A published S3 MINI PRO example uses this same pattern: enable </span><code><span>RGB_POWER</span></code><span>, call </span><code><span>s3minipro.rgb_led(...)</span></code><span>, and then disable the LED when finished.</span></p><div><hr></div><h2><span>4. Understanding RGB Values</span></h2><p><span>RGB colours are produced using three values:</span></p><pre><code><span>Red, Green, Blue</span></code></pre><p><span>Each value normally ranges from:</span></p><pre><code><span>0 to 255</span></code></pre><p><span>Examples:</span></p><pre><code><span>s3minipro.rgb_led(255, 0, 0)</span></code></pre><p><span>Red</span></p><pre><code><span>s3minipro.rgb_led(0, 255, 0)</span></code></pre><p><span>Green</span></p><pre><code><span>s3minipro.rgb_led(0, 0, 255)</span></code></pre><p><span>Blue</span></p><pre><code><span>s3minipro.rgb_led(255, 255, 255)</span></code></pre><p><span>White</span></p><pre><code><span>s3minipro.rgb_led(0, 0, 0)</span></code></pre><p><span>Off</span></p><div><hr></div><h2><span>5. Example: Cycling Through Colours</span></h2><p><span>A simple RGB LED exercise can cycle through several colours:</span></p><pre><code><span>import time
import s3minipro
from machine import Pin

power = Pin(s3minipro.RGB_POWER, Pin.OUT, value=1)

s3minipro.rgb_led(255, 0, 0)
time.sleep_ms(500)

s3minipro.rgb_led(0, 255, 0)
time.sleep_ms(500)

s3minipro.rgb_led(0, 0, 255)
time.sleep_ms(500)

s3minipro.rgb_led(0, 0, 0)

power.value(0)</span></code></pre><div><hr></div><h2><span>6. How the Program Works</span></h2><h3><span>Import the Required Modules</span></h3><pre><code><span>import time
import s3minipro
from machine import Pin</span></code></pre><p><code><span>Pin</span></code><span> provides access to the ESP32-S3 GPIO pins.</span></p><p><code><span>time</span></code><span> is used to create delays.</span></p><p><code><span>s3minipro</span></code><span> contains board-specific definitions and helper functions.</span></p><div><hr></div><h3><span>Enable RGB LED Power</span></h3><pre><code><span>power = Pin(s3minipro.RGB_POWER, Pin.OUT, value=1)</span></code></pre><p><span>This configures the RGB LED power GPIO as an output and turns the LED power supply on.</span></p><div><hr></div><h3><span>Set the Colour</span></h3><pre><code><span>s3minipro.rgb_led(255, 0, 0)</span></code></pre><p><span>The three numbers represent:</span></p><pre><code><span>Red = 255
Green = 0
Blue = 0</span></code></pre><p><span>Therefore the LED appears red.</span></p><div><hr></div><h3><span>Add a Delay</span></h3><pre><code><span>time.sleep_ms(500)</span></code></pre><p><span>The program waits for 500 milliseconds before changing to the next colour.</span></p><div><hr></div><h3><span>Turn the LED Off</span></h3><pre><code><span>s3minipro.rgb_led(0, 0, 0)</span></code></pre><p><span>Setting all three colour values to zero turns the light output off.</span></p><p><span>The power line can also be disabled:</span></p><pre><code><span>power.value(0)</span></code></pre><div><hr></div><h2><span>7. Exercises</span></h2><p><span>The RGB LED exercises can be used to experiment with:</span></p><ul><li><p><span>Single-colour output</span></p></li><li><p><span>Blinking</span></p></li><li><p><span>Colour sequences</span></p></li><li><p><span>Repeating patterns</span></p></li><li><p><span>Different delay times</span></p></li><li><p><span>User-defined colours</span></p></li><li><p><span>Functions for colour control</span></p></li><li><p><span>LED animations</span></p></li></ul><p><span>The exercise files should be linked from this page as they are added to the repository.</span></p><div><hr></div><h2><span>8. Possible Modifications</span></h2><p><span>The RGB examples can be extended by:</span></p><ul><li><p><span>Changing the colour values</span></p></li><li><p><span>Changing delay times</span></p></li><li><p><span>Repeating sequences with loops</span></p></li><li><p><span>Creating smooth colour transitions</span></p></li><li><p><span>Creating custom functions for different colours</span></p></li><li><p><span>Controlling the LED with push buttons</span></p></li><li><p><span>Using the LED as a status indicator</span></p></li><li><p><span>Combining the LED with the display or IMU</span></p></li></ul><p><span>For example:</span></p><pre><code><span>def show_red():
    s3minipro.rgb_led(255, 0, 0)</span></code></pre><p><span>This improves code organization compared with repeatedly writing the same command.</span></p><div><hr></div><h2><span>9. Programming Concepts Introduced</span></h2><p><span>The RGB LED exercises introduce several important programming concepts:</span></p><ul><li><p><span>Importing modules</span></p></li><li><p><span>Variables</span></p></li><li><p><span>GPIO configuration</span></p></li><li><p><span>Function calls</span></p></li><li><p><span>RGB colour representation</span></p></li><li><p><span>Delays</span></p></li><li><p><span>Loops</span></p></li><li><p><span>Functions</span></p></li><li><p><span>Code organization</span></p></li></ul><p><span>These concepts will later be reused when working with other onboard devices.</span></p><div><hr></div><h2><span>10. Key Lesson</span></h2><p><span>The RGB LED exercise is not only about producing colours.</span></p><p><span>The main objective is to understand the relationship between:</span></p><pre><code><span>MicroPython Code
       ↓
GPIO Control
       ↓
RGB LED Hardware
       ↓
Visible Colour</span></code></pre><p><span>Understanding this connection between software and hardware is one of the main foundations of the course.</span></p></body></html><!--EndFragment-->
</body>
</html>