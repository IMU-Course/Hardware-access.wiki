<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Push Buttons and Switches</span></h1><p><span>The WEMOS S3 MINI PRO includes three onboard push buttons that can be used as digital inputs.</span></p><p><span>These buttons allow the user to interact with a program by pressing or releasing them.</span></p><p><span>They are useful for learning:</span></p><ul><li><p><span>Digital input</span></p></li><li><p><span>Reading GPIO states</span></p></li><li><p><span>Pull-up and pull-down logic</span></p></li><li><p><span>Button polling</span></p></li><li><p><span>Switch bouncing</span></p></li><li><p><span>Software debouncing</span></p></li><li><p><span>Interrupts</span></p></li><li><p><span>Controlling other onboard devices</span></p></li></ul><div><hr></div><h2><span>1. Onboard Button Connections</span></h2><p><span>The S3 MINI PRO contains three onboard push buttons.</span></p><p><span>Their connections are:</span></p>
Button | GPIO
-- | --
Button 1 | GPIO0
Button 2 | GPIO47
Button 3 | GPIO48

<p><span>Because the buttons are already mounted on the board, no external wiring is required for the basic exercises.</span></p><div><hr></div><h2><span>2. Digital Input</span></h2><p><span>A push button is treated as a </span><strong><span>digital input</span></strong><span>.</span></p><p><span>A digital input normally has two possible states:</span></p><pre><code><span>HIGH
LOW</span></code></pre><p><span>or:</span></p><pre><code><span>1
0</span></code></pre><p><span>The ESP32-S3 reads the voltage level on the GPIO pin to determine whether the button is pressed or released.</span></p><div><hr></div><h2><span>3. Configuring a Button in MicroPython</span></h2><p><span>A button can be configured using the </span><code><span>Pin</span></code><span> class.</span></p><p><span>Example:</span></p><pre><code><span>from machine import Pin

button = Pin(47, Pin.IN)</span></code></pre><p><span>This configures GPIO47 as an input.</span></p><p><span>The state can then be read using:</span></p><pre><code><span>button.value()</span></code></pre><p><span>The returned value will normally be:</span></p><pre><code><span>0</span></code></pre><p><span>or:</span></p><pre><code><span>1</span></code></pre><p><span>depending on the circuit and whether the button is pressed.</span></p><div><hr></div><h2><span>4. Pull-Up and Pull-Down Resistors</span></h2><p><span>A GPIO input should not normally be left floating.</span></p><p><span>A floating pin may randomly change between HIGH and LOW because it has no defined electrical state.</span></p><p><span>Microcontrollers therefore use </span><strong><span>pull-up</span></strong><span> or </span><strong><span>pull-down</span></strong><span> resistors.</span></p><p><span>Example using an internal pull-up resistor:</span></p><pre><code><span>from machine import Pin

button = Pin(47, Pin.IN, Pin.PULL_UP)</span></code></pre><p><span>With a pull-up configuration, the button may behave like this:</span></p><pre><code><span>Released -&gt; 1
Pressed  -&gt; 0</span></code></pre><p><span>This is known as </span><strong><span>active-low logic</span></strong><span>.</span></p><p><span>The exact behaviour should always be confirmed from the board schematic or by testing the device.</span></p><div><hr></div><h2><span>5. Reading a Button</span></h2><p><span>A simple program can continuously read the state of a button.</span></p><pre><code><span>from machine import Pin
import time

button = Pin(47, Pin.IN, Pin.PULL_UP)

while True:
    print(button.value())
    time.sleep_ms(100)</span></code></pre><p><span>When the button is pressed and released, the values printed in the terminal will change.</span></p><div><hr></div><h2><span>6. Button Polling</span></h2><p><strong><span>Polling</span></strong><span> means repeatedly checking the state of the button inside the program.</span></p><p><span>For example:</span></p><pre><code><span>while True:
    if button.value() == 0:
        print("Button pressed")</span></code></pre><p><span>The program continuously checks:</span></p><pre><code><span>Is the button pressed?</span></code></pre><p><span>and responds when the required condition is detected.</span></p><p><span>Polling is simple and useful for learning basic input handling.</span></p><div><hr></div><h2><span>7. Switch Bouncing</span></h2><p><span>Mechanical push buttons do not always produce one perfectly clean electrical transition.</span></p><p><span>When the contacts inside a button touch, they may rapidly make and break contact for a very short period.</span></p><p><span>Instead of:</span></p><pre><code><span>0 -&gt; 1</span></code></pre><p><span>the signal may temporarily behave like:</span></p><pre><code><span>0 -&gt; 1 -&gt; 0 -&gt; 1 -&gt; 0 -&gt; 1</span></code></pre><p><span>before settling.</span></p><p><span>This effect is called </span><strong><span>switch bouncing</span></strong><span>.</span></p><p><span>Without handling it, one physical button press may be detected several times by the program.</span></p><div><hr></div><h2><span>8. Software Debouncing</span></h2><p><strong><span>Debouncing</span></strong><span> is the process of preventing these rapid unwanted transitions from being interpreted as multiple button presses.</span></p><p><span>A simple software debounce can be created by adding a short delay after detecting a press.</span></p><p><span>Example:</span></p><pre><code><span>from machine import Pin
import time

button = Pin(47, Pin.IN, Pin.PULL_UP)

while True:
    if button.value() == 0:
        print("Button pressed")

        time.sleep_ms(50)

        while button.value() == 0:
            pass</span></code></pre><p><span>The delay gives the physical contacts time to settle.</span></p><p><span>More advanced debounce methods can also use:</span></p><ul><li><p><span>Timers</span></p></li><li><p><span>State tracking</span></p></li><li><p><span>Time comparisons</span></p></li><li><p><span>Interrupts</span></p></li></ul><div><hr></div><h2><span>9. Detecting a Single Press</span></h2><p><span>Sometimes the program should respond only once for each press.</span></p><p><span>A simple approach is to remember the previous button state.</span></p><pre><code><span>from machine import Pin
import time

button = Pin(47, Pin.IN, Pin.PULL_UP)

previous_state = 1

while True:
    current_state = button.value()

    if previous_state == 1 and current_state == 0:
        print("Button pressed")

    previous_state = current_state

    time.sleep_ms(10)</span></code></pre><p><span>This detects the change from:</span></p><pre><code><span>Released -&gt; Pressed</span></code></pre><p><span>rather than repeatedly responding while the button is being held.</span></p><div><hr></div><h2><span>10. Using Buttons to Control Other Devices</span></h2><p><span>Buttons become more useful when they control another onboard device.</span></p><p><span>For example:</span></p><pre><code><span>Button
  |
  v
MicroPython Program
  |
  v
RGB LED</span></code></pre><p><span>A button could be used to:</span></p><ul><li><p><span>Turn an LED on or off</span></p></li><li><p><span>Change RGB LED colours</span></p></li><li><p><span>Change a display screen</span></p></li><li><p><span>Start an animation</span></p></li><li><p><span>Increase or decrease a value</span></p></li><li><p><span>Move an object in a game</span></p></li><li><p><span>Select a menu option</span></p></li></ul><p><span>These combinations will become more important later in the course.</span></p><div><hr></div><h2><span>11. Example: Button Controlling an LED</span></h2><p><span>A basic example is:</span></p><pre><code><span>from machine import Pin
import time
import s3minipro

button = Pin(47, Pin.IN, Pin.PULL_UP)

while True:
    if button.value() == 0:
        s3minipro.rgb_led(255, 0, 0)
    else:
        s3minipro.rgb_led(0, 0, 0)

    time.sleep_ms(20)</span></code></pre><p><span>In this example:</span></p><ul><li><p><span>Pressing the button turns the RGB LED red.</span></p></li><li><p><span>Releasing the button turns the LED off.</span></p></li></ul><p><span>This demonstrates how an input device can control an output device.</span></p><div><hr></div><h2><span>12. Interrupts</span></h2><p><span>Instead of checking the button continuously using polling, the ESP32-S3 can also react automatically when the button changes state.</span></p><p><span>This is done using an </span><strong><span>interrupt</span></strong><span>.</span></p><p><span>Example:</span></p><pre><code><span>from machine import Pin

button = Pin(47, Pin.IN, Pin.PULL_UP)

def button_pressed(pin):
    print("Button pressed")

button.irq(
    trigger=Pin.IRQ_FALLING,
    handler=button_pressed
)</span></code></pre><p><span>Here, the function:</span></p><pre><code><span>button_pressed()</span></code></pre><p><span>is called automatically when the button changes from HIGH to LOW.</span></p><p><span>Interrupts allow the processor to perform other work instead of continuously checking the button.</span></p><div><hr></div><h2><span>13. Avoiding Unnecessary Global Variables</span></h2><p><span>One programming practice discussed during the course is to avoid unnecessary global variables.</span></p><p><span>Instead of making every value global, variables should remain inside the function or class where they are needed.</span></p><p><span>For example:</span></p><pre><code><span>def read_button():
    state = button.value()
    return state</span></code></pre><p><span>Here, </span><code><span>state</span></code><span> exists only inside the function.</span></p><p><span>This helps improve:</span></p><ul><li><p><span>Code readability</span></p></li><li><p><span>Maintainability</span></p></li><li><p><span>Reusability</span></p></li><li><p><span>Debugging</span></p></li></ul><div><hr></div><h2><span>14. Exercises</span></h2><p><span>The push-button exercises should explore concepts such as:</span></p><ul><li><p><span>Reading button states</span></p></li><li><p><span>Detecting press and release</span></p></li><li><p><span>Button polling</span></p></li><li><p><span>Software debouncing</span></p></li><li><p><span>Detecting a single press</span></p></li><li><p><span>Using multiple buttons</span></p></li><li><p><span>Controlling LEDs with buttons</span></p></li><li><p><span>Using buttons with the display</span></p></li><li><p><span>Interrupt-driven input</span></p></li></ul><p><span>The exercise files should be linked from this page as they are added to the repository.</span></p><div><hr></div><h2><span>15. Possible Modifications</span></h2><p><span>Button programs can be extended by:</span></p><ul><li><p><span>Using one button to cycle through RGB colours</span></p></li><li><p><span>Using two buttons to increase and decrease a value</span></p></li><li><p><span>Using buttons to select menu options</span></p></li><li><p><span>Using buttons to move objects on the display</span></p></li><li><p><span>Combining buttons with timers</span></p></li><li><p><span>Using button interrupts instead of polling</span></p></li><li><p><span>Comparing different debounce methods</span></p></li></ul><div><hr></div><h2><span>16. Key Lesson</span></h2><p><span>Push buttons demonstrate how the microcontroller receives information from the outside world.</span></p><p><span>The basic relationship is:</span></p><pre><code><span>Physical Button Press
        |
        v
GPIO Input
        |
        v
MicroPython Program
        |
        v
Program Decision
        |
        v
LED / Display / Other Device</span></code></pre><p><span>Understanding how to correctly detect and handle button presses is an important foundation for interactive embedded systems.</span></p></body></html><!--EndFragment-->
</body>
</html>