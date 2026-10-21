<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>ST7789 Display</span></h1><p><span>The S3 MINI PRO used in this course includes an onboard </span><strong><span>0.85-inch 128 × 128 TFT display</span></strong><span> controlled by the </span><strong><span>ST7789 display controller</span></strong><span>.</span></p><p><span>The display gives the ESP32-S3 a visual output interface that can be used for:</span></p><ul><li><p><span>Text</span></p></li><li><p><span>Numbers</span></p></li><li><p><span>Shapes</span></p></li><li><p><span>Graphics</span></p></li><li><p><span>Images</span></p></li><li><p><span>Animations</span></p></li><li><p><span>Clocks</span></p></li><li><p><span>Menus</span></p></li><li><p><span>Sensor information</span></p></li><li><p><span>Interactive programs</span></p></li><li><p><span>Simple games</span></p></li></ul><div><hr></div><h2><span>1. Display Specifications</span></h2>
Feature | Description
-- | --
Display Type | TFT LCD
Controller | ST7789
Screen Size | 0.85 inch
Resolution | 128 × 128 pixels
Communication | SPI
Board | WEMOS S3 MINI PRO

<p><span>These files should be linked to the corresponding source files in the repository.</span></p><div><hr></div><h2><span>16. Modifying the Examples</span></h2><p><span>An important part of the course is not just running the examples but modifying them.</span></p><p><span>Possible modifications include:</span></p><ul><li><p><span>Changing displayed text</span></p></li><li><p><span>Changing colours</span></p></li><li><p><span>Moving text to another position</span></p></li><li><p><span>Changing fonts</span></p></li><li><p><span>Changing background images</span></p></li><li><p><span>Changing image order</span></p></li><li><p><span>Changing slideshow delay</span></p></li><li><p><span>Adding buttons</span></p></li><li><p><span>Changing the clock</span></p></li><li><p><span>Adding animations</span></p></li><li><p><span>Combining text and images</span></p></li></ul><p><span>This helps develop an understanding of how the driver functions work.</span></p><div><hr></div><h2><span>17. Buttons and the Display</span></h2><p><span>The onboard buttons can be combined with the display to create interactive programs.</span></p><p><span>Examples include:</span></p><pre><code><span>Button Press
    |
    v
Program Detects Input
    |
    v
Change Display</span></code></pre><p><span>Buttons could be used to:</span></p><ul><li><p><span>Change images</span></p></li><li><p><span>Change screens</span></p></li><li><p><span>Increase or decrease values</span></p></li><li><p><span>Change the clock</span></p></li><li><p><span>Move objects</span></p></li><li><p><span>Navigate menus</span></p></li><li><p><span>Control a game</span></p></li></ul><p><span>This is one of the first stages of combining multiple onboard devices.</span></p><div><hr></div><h2><span>18. Animation</span></h2><p><span>Animation can be created by repeatedly updating the display.</span></p><p><span>For example:</span></p><pre><code><span>Draw Object
     |
     v
Wait
     |
     v
Erase / Redraw Object
     |
     v
Change Position
     |
     v
Repeat</span></code></pre><p><span>Animation introduces concepts such as:</span></p><ul><li><p><span>Timing</span></p></li><li><p><span>Coordinates</span></p></li><li><p><span>Loops</span></p></li><li><p><span>Screen refresh</span></p></li><li><p><span>Object movement</span></p></li></ul><div><hr></div><h2><span>19. Pong / Ping-Pong Game</span></h2><p><span>One suggested exercise is to investigate how a simple </span><strong><span>Pong game</span></strong><span> could be created.</span></p><p><span>A basic Pong-style application could combine:</span></p><pre><code><span>Display
+
Graphics
+
Buttons
+
Timing
+
Game Logic</span></code></pre><p><span>The display would draw:</span></p><ul><li><p><span>Ball</span></p></li><li><p><span>Paddle(s)</span></p></li><li><p><span>Score</span></p></li></ul><p><span>The buttons could control paddle movement.</span></p><p><span>This exercise would help demonstrate how several concepts from earlier exercises can be combined into one interactive program.</span></p><div><hr></div><h2><span>20. Avoiding Unnecessary Global Variables</span></h2><p><span>As display programs become larger, code organization becomes increasingly important.</span></p><p><span>Instead of storing every value globally, related information can be kept:</span></p><ul><li><p><span>Inside functions</span></p></li><li><p><span>Inside classes</span></p></li><li><p><span>As function parameters</span></p></li><li><p><span>As local variables</span></p></li></ul><p><span>For example, instead of repeatedly modifying a global display state, a function can be written to handle a particular screen:</span></p><pre><code><span>def show_home_screen(tft):
    # Draw the home screen
    pass</span></code></pre><p><span>This makes larger programs easier to:</span></p><ul><li><p><span>Read</span></p></li><li><p><span>Modify</span></p></li><li><p><span>Test</span></p></li><li><p><span>Debug</span></p></li><li><p><span>Reuse</span></p></li></ul><div><hr></div><h2><span>21. What to Explore</span></h2><p><span>During the display stage of the course, experiment with:</span></p><ul><li><p><span>Text</span></p></li><li><p><span>Different fonts</span></p></li><li><p><span>Colours</span></p></li><li><p><span>Lines</span></p></li><li><p><span>Rectangles</span></p></li><li><p><span>Circles</span></p></li><li><p><span>Images</span></p></li><li><p><span>JPG files</span></p></li><li><p><span>PNG files</span></p></li><li><p><span>Slideshows</span></p></li><li><p><span>Scrolling</span></p></li><li><p><span>Rotation</span></p></li><li><p><span>Animation</span></p></li><li><p><span>Buttons</span></p></li><li><p><span>Interactive interfaces</span></p></li><li><p><span>Simple games</span></p></li></ul><p><span>The aim is to understand what the display driver can do and how its functions can be used to build more complex applications.</span></p><div><hr></div><h2><span>22. Key Lesson</span></h2><p><span>The display introduces a much richer form of output than the RGB LED.</span></p><p><span>The relationship can be represented as:</span></p><pre><code><span>MicroPython Program
        |
        v
ST7789 Driver
        |
        v
SPI Communication
        |
        v
ESP32-S3 GPIO
        |
        v
ST7789 Controller
        |
        v
TFT Display
        |
        v
Text / Graphics / Images</span></code></pre><p><span>The main objective is not simply to display something on the screen, but to understand how the software driver allows MicroPython to control the display hardware.</span></p></body></html><!--EndFragment-->
</body>
</html>