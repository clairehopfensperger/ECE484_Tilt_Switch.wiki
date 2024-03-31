## Circuit Design
***NOTE: The tilt switches shown in the setup images (SW-200D) are not the same tilt switch type I interfaced with (SW-520D), they were just the only ones available on Tinkercad.***

### Initial Circuit Setup: XY Plane Level
<p align = "left">
  <img src = "https://github.com/clairehopfensperger/ECE484_Tilt_Switch/blob/main/media/tilt_level_setup.png" width = 600>
</p>

Initially, all of my tilt switches were connected to pins in the same Arduino port (port D), so my helper functions only needed to work for port D pins.

<br>

### Revised Circuit Setup: Controller and XY Plane Level
<p align = "left">
  <img src = "https://github.com/clairehopfensperger/ECE484_Tilt_Switch/blob/main/media/tilt_controller_level_setup.png" width = 600>
</p>

Because I added the LCD screen, I had to adjust which digital pins my tilt switches were connected to. Now, since I have tilt switches connected to Arduino port B and port D pins, I had to figure out how to adjust the helper functions so that all of the tilt switches could function while being in two different Arduino ports.

<br>

## Software Design

### Initial Program: XY Plane Level

#### tilt_level.c
As seen below, I had constant variables that held the number of tilt switches I was using and which pins they were connected to. Then, I traversed through the array holding the tilt switch pins and set them to be inputs. Initially, I had all of my tilt switches connected to Arduino port D pins, so I could put all of the pin locations in the same array.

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
```c
// Checks what state the tilt switch connected to tiltSwitchPin is in.
int checkState(int tiltSwitchPin)
{
    return (PIND & (1 << tiltSwitchPin));  // tilt switch must be in port D
}
```
```c
// Checks if all of the tilt switches are in their ON state.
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