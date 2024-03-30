## Objective
My goal was to interface a tilt switch (more information in [README](https://github.com/clairehopfensperger/ECE484_Tilt_Switch)) with an Arduino UNO R3 and bring value to the project.
<br><br>

## Approach
Since the tilt switch is a very simple "chip" and is in one of two states ("ON" or "OFF") at all times, I decided that I would make a library of helper functions to help the user create more complex projects using the tilt switch. 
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

## Running Programs on the Arduino UNO R3
When compiling and uploading programs to the Arduino, the user can adjust the **compile_script.py** to match their system directories and files. First, the user should change the `path_win_avr` variable to match the path of where their avr package is located. Then, the user should adjust the `files_to_compile`, `directories`, and `file_to_compile` variables to match what files they are compiling and uploading to the Arduino. 
<br> 

For example, as seen below, my main file I am compiling is 'tilt_test' as included in `files_to_compile` and `file_to_compile`, and the other files I must compile with it are 'libTiltSwitch/tilt_switch' (the tilt switch library files) and 'libLCD/HD44780' (the LCD library files) as included in `files_to_compile`. I also included what directories those files are within in the `directories` variable.

```py
# tilt test
files_to_compile = ['tilt_test', 'libTiltSwitch/tilt_switch', 'libLCD/HD44780'] 
directories = ['libTiltSwitch', 'libLCD']
file_to_compile = 'tilt_test'
```

Once the **compile_script.py** is adjusted, the user should go to the terminal, navigate to where all of the program files and compile script are, and run `python3 compile_script.py 4 [COM]` where [COM] is the name of their computer's COM port that their Arduino is plugged into. If the compile script ran successfully, the program is compiled and uploaded to the Arduino now!