Once the software is installed, it must be calibrated so that the on screen measurements work.  This step also trims the viewable area so that only the screen of the oscilloscope is displayed in the software.

### Calibration
1.  Start the program and select the correct webcam from the selection box:
[[images/CameraSelection.png]]

Your camera may have a different name.  The C270 webcam I use shows up as a "UVC Camera" with some hexadecimal identifier.

2.  You should now see the screen of your oscilloscope on your monitor.
3.  Click on the "Calibrate" button:

[[images/calibratebutton.png]]

4.  The "Calibration" window will open:

[[images/calibratewindow.png]]

5.  Turn up the backlight on the scope so that you can see the grid markings:
[[images/originalgrid.png]]

6.  Count the number of grid lines from top to bottom and subtract 1.  For my oscilloscope, that's 7 lines from top to bottom.  Subtract 1, and that's 6.  Put that number in the "Vertical Divisions" field.
7.  Count the number of grid lines from left to right and subtract 1.  For my oscilloscope, that's 9 lines from left to right.  Subtract 1, and that's 8.  Put that number in the "Horizontal Divisions" field.
8.  Use the mouse to move the cursors to mark the visible edges of the oscilloscope screen. The cursors are the triple blue lines.  Click inside the cursor and move the mouse - the cursor will follow.  There are two horizontal cursors and two vertical cursors.  There is also a horizontal cursor in grey.  One of the blue cursors will usually be hidden behind the grey cursor on start up.  Just move the grey one out of the way.  You only need the blue ones for the calibration.

Marked screen edges:

[[images/visiblearea.png]]

9.  Click the "Crop" button.  The D43 display will now only show area inside the cursors.

10.  Mark the outside lines of the original grid with the cursors:

[[images/gridselected.png]]

11.  Click the "Grid" button.  Calibration is complete.  The grid lines that the software draws on the screen should now lie exactly on the original grid lines:

[[images/gridcalibrated.png]]

12.  If the calibration isn't as exact as you'd like, click the "Reset" button and try again.

12.  Turn down the backlight on the oscilloscope.  The final calibrated display looks like this:

[[images/done.png]]

13.  Close the calibration window.

14.  The calibration data are saved automatically during the calibration and will be reloaded each time the program starts.

You can move the calibration window around the screen if needed.  On my OpenSuse Linux system, I have to press the "Alt" key and click on it with the mouse to move it.

