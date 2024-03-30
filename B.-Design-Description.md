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
<br>