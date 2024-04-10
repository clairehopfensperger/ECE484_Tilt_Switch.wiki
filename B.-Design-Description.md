## Circuit Design
***NOTE: The tilt switches shown in the setup images (SW-200D) are not the same tilt switch type I interfaced with (SW-520D), they were just the only ones available on Tinkercad.***

### Initial Circuit Setup: XY Plane Level
<p align = "left">
  <img src = "https://github.com/clairehopfensperger/ECE484_Tilt_Switch/blob/main/media/tilt_level_setup.png" width = 600>
</p>

Initially, all of my tilt switches were connected to pins in the same Arduino port (port D), so my tilt switch library functions only needed to work for port D pins.

<br>

### Revised Circuit Setup: XY Plane Level and Controller
<p align = "left">
  <img src = "https://github.com/clairehopfensperger/ECE484_Tilt_Switch/blob/main/media/tilt_controller_level_setup.png" width = 600>
</p>

Because I added the LCD screen, I had to adjust which digital pins my tilt switches were connected to. Now, since I have tilt switches connected to Arduino port B and port D pins, I had to figure out how to adjust the tilt switch library functions so that all of the tilt switches could function while being in two different Arduino ports.

<br>

## Software Design

### Initial Program: XY Plane Level

#### tilt_level.c
In this first design, I had a constant integer variable holding the number of tilt switches I was using and an integer array holding which pins the tilt switches were connected to. I traversed through the tilt switch pins array and set the pins to be inputs. Initially, I had all of my tilt switches connected to Arduino port D pins, so I could put all of the pin locations in the same array as seen below.

```c
const int numTiltSwitches = 4;
int tiltSwitches[numTiltSwitches];
tiltSwitches[0] = PD2;
tiltSwitches[1] = PD3;
tiltSwitches[2] = PD4;
tiltSwitches[3] = PD5;

for (int i = 0; i < numTiltSwitches; i++) {
    // Set tilt switch pins as input
    DDRD &= ~(1 << tiltSwitches[i]);
}
```

To check if the breadboard was level, I used the helper function `checkAllOn()` from **libTiltSwitch/tilt_switch.c** inside a while loop to constantly check if all of the tilt switches are connected. I then turned on an LED connected to digital pin 8 whenever the breadboard was level and turned the LED off when it was not level.

```c
while(1)
{     
    if (checkAllOn(numTiltSwitches, tiltSwitches))
    {
        // Turning output pin on
        PORTB |= _BV(PORTB0);
    }
    else
    {
        // Turning output pin off
        PORTB &= ~_BV(PORTB0);
    }  
    _delay_ms(100);
}
```

<br>

#### libTiltSwitch/tilt_switch.c
In my tilt switch library, I made a handful of helper functions which include the two functions shown below. Since I initially only had tilt switches connected to Arduino port D pins, I only needed to make the helper functions work for port D. At this point, the `checkState()` function can only check the state of a tilt switch connected to a port D pin.


```c
/**
 * Checks what state the tilt switch connected to tiltSwitchPin is in.
 * @param tiltSwitchPin which pin the tilt switch is connected to.
 * @return An int being 1 or 0 representing a HIGH or LOW signal; HIGH (1)
 *      means the tilt switch is in its OFF state, and LOW (0) means its in
 *      its ON state.
*/
int checkState(int tiltSwitchPin)
{
    return (PIND & (1 << tiltSwitchPin));  // tilt switch must be in port D
}
```

The `checkAllOn()` function below iterates through all of the tilt switch pins and checks their states using the `checkState()` function above. I purposefully put all of the tilt switch pins in an array so that I could more efficiently iterate through them all.

```c
/**
 * Checks if all of the tilt switches are in their ON state.
 * @param numTiltSwitches how many tilt switches are connected to the system.
 * @param tiltSwitches integer array of tilt switch pins.
 * @return An int being 1 or 0, 1 (true) meaning all tilt switches are in ON state,
 *      0 (false) meaning not all tilt switches are in ON state.
*/
int checkAllOn(int numTiltSwitches, int tiltSwitches[])
{
    int on = 1;
    for (int i = 0; i < numTiltSwitches; i++)
    {
        if (checkState(tiltSwitches[i]))
        {
            on = 0;
            return on;
        }
    }
    return on;
}
```
<br>

### Revised Program: XY Plane Level and Controller

#### tilt_level.c and tilt_control.c
Since I revised my circuit setup to include the LCD screen, I now needed to be able to use tilt switches connected to the Arduino ports B and D simultaneously, so my initial programs now did not work. My revised programs now include two tilt switch arrays, one for port B tilt switch pins and another for port D tilt switch pins. Then, to clean up the main code a bit, I made `setupTiltSwitches(B/D)()` functions that set all the tilt switch pins in each Arduino port to inputs.

```c
// B port tilt switch pins.
const int numTiltSwitchesB = 2;
int tiltSwitchesB[numTiltSwitchesB];
tiltSwitchesB[0] = PB0;
tiltSwitchesB[1] = PB1;
setupTiltSwitchesB(numTiltSwitchesB, tiltSwitchesB);

// D port tilt switch pins.
const int numTiltSwitchesD = 2;
int tiltSwitchesD[numTiltSwitchesD];
tiltSwitchesD[0] = PD2;
tiltSwitchesD[1] = PD3;
setupTiltSwitchesD(numTiltSwitchesD, tiltSwitchesD);
```
<br>

#### tilt_level.c
In this revised program, I am still using the `checkAllOn()` function, but I revised it so it could check tilt switch pins connected to both ports B and D.

```c
if (checkAllOn(numTiltSwitchesB, tiltSwitchesB, numTiltSwitchesD,
    tiltSwitchesD))
{
    // Turning output pin on
    PORTB |= _BV(PORTB5);
    LCD_PrintString("Level!");
}
```
<br>

#### tilt_control.c
To make my tilt switch controller, I correlated each tilt switch with a direction and made four if-statements for each direction that checked the state of the correlating tilt switch. For example, the if-statement for moving a character up on the LCD screen is shown below. If `checkState(B/D)()` returns a HIGH, that means the switch is tilted, and the character on the LCD screen should move in that correlating direction.

```c
// Move character up
if (checkStateB(tiltSwitchesB[0]))
{
    if (row - 1 < 0)
    {
        row = row;
    }
    else 
    {
        row--;
    }
    LCD_Clear();
    LCD_GotoXY(column, row);
    LCD_PrintChar('!');
}
```
<br>

#### libTiltSwitch/tilt_switch.c
The main changes I made to the tilt switch library were adjusting all of the functions so that they would work with pins in both Arduino ports B and D. This change included making duplicates of functions so there would be one for port B and another for port D.
<br>

The following two code snippets are examples of functions specifically made for port B pins, but there are also matching port D functions included in the library as well. These functions are used in the revised code snippets shown above.

```c
/**
 * Sets port B tilt switch pins as input.
 * @param numTiltSwitches how many port B tilt switches are connected to the
 *      system.
 * @param tiltSwitches integer array of tilt switch pins.
*/
void setupTiltSwitchesB(int numTiltSwitchesB, int tiltSwitchesB[])
{
    for (int i = 0; i < numTiltSwitchesB; i++) {
        DDRB &= ~(1 << tiltSwitchesB[i]);
    }
}
```

```c
/**
 * Checks the state of the tilt switch connected to tiltSwitchPin in port B.
 * @param tiltSwitchPin which pin the tilt switch is connected to.
 * @return An int being 1 or 0 representing a HIGH or LOW signal; HIGH (1)
 *      means the tilt switch is in its OFF state, and LOW (0) means its in
 *      its ON state.
*/
int checkStateB(int tiltSwitchPin)
{
    return (PINB & (1 << tiltSwitchPin));
}
```
<br>

Another adjustment I made to the tilt switch library was to `checkAllOn()` so that it could check pins in ports B and D in the same function call.
```c
/**
 * Checks if all of the tilt switches are in their ON state.
 * @param numTiltSwitchesB how many tilt switches are connected to port B.
 * @param numTiltSwitchesD how many tilt switches are connected to port D.
 * @param tiltSwitchesB integer array of tilt switch pins in port B.
 * @param tiltSwitchesD integer array of tilt switch pins in port D.
 * @return An int being 1 or 0, 1 (true) meaning all tilt switches are in ON state,
 *      0 (false) meaning not all tilt switches are in ON state.
*/
int checkAllOn(int numTiltSwitchesB, int tiltSwitchesB[], int numTiltSwitchesD,
        int tiltSwitchesD[])
{
    int on = 1;
    // Check tilt switches connected to port B
    for (int i = 0; i < numTiltSwitchesB; i++)
    {
        if (checkStateB(tiltSwitchesB[i]))
        {
            on = 0;
            return on;
        }
    }
    // Check tilt switches connected to port D
    for (int i = 0; i < numTiltSwitchesD; i++)
    {
        if (checkStateD(tiltSwitchesD[i]))
        {
            on = 0;
            return on;
        }
    }
    return on;
}
```
<br>

___
### Next Page: <a href="https://github.com/clairehopfensperger/ECE484_Tilt_Switch/wiki/C.-Results">C. Results</a>