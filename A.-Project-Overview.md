## Objective
My goal was to interface a tilt switch (more information in [README](https://github.com/clairehopfensperger/ECE484_Tilt_Switch)) with an Arduino UNO R3 and bring value to the project.
<br><br>

## Approach
Since the tilt switch is a very simple "chip" and is in one of two states ("ON" or "OFF") at all times, I decided that I would make a C library of helper functions to help the user create more complex projects using the tilt switch. 
<br>

### Steps I Took to Create the Tilt Switch Library:
<ol>
<li>Decided how I wanted to interface the tilt switch (I decided to start with an XY plane level)</li>
<li>Interfaced the tilt switch XY plane level in the Arduino IDE</li>
<li>Came up with what kind of helper functions I wanted to create in C</li>
<li>Created python compile script, tilt switch library .c and .h files, and main program .c file</li>
<li>Used previous labs as guidance for programming</li>
<li>Went through a bit of trial and error to figure out how to read tilt switch values</li>
<li>Made a working XY plane level in C code!</li>
<li>Started working on a tilt switch controller</li>
<li>Went through more trial and error to figure out how to use tilt switches in different Arduino ports</li>
<li>Adjusted library helper functions to work with Arduino ports B and D</li>
<li>Made a working controller that moved a character on an LCD screen!</li>
</ol>
<br>

___
### Next page: <a href="https://github.com/clairehopfensperger/ECE484_Tilt_Switch/wiki/B.-Design-Description">B. Design Description</a>