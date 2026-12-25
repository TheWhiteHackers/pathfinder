> [!CAUTION]
> This is my first hardware program!

# Pathfinder
For week four of Half Life, I created a board that can be used for multiple things.

Here is what the final design looks like! I wanted to go with a game theme, so a lot of the images on the board are related to games.
![picture one](imgs/threed.png)

In KiCad, this is what my PCB and Schematic Editor looked like! It was pretty easy to figure out with the tutorial, and my previous experience from prior weeks helped too!
![picture two](imgs/pcb.png)
![picture four](imgs/schem.png)

## Fidget...
The board can be used as a fidget with 4 buttons when it is not plugged into the computer. Just in case I have to explain this, basically there are a lot of keyboard fidget toys online; if you are unsure what these are, you can search them up. My PCB board also has buttons that are keyboard caps & switches. If you want, you can fidget with it. 

## ...and Play Games
I programmed the board so that the 4 buttons can be used to play arrow/WASD games! The buttons are specifically shaped the way keyboard arrow keys are, specifically for this purpose. I think this is straightforward; however, just in case, you press the up arrow and the character (or whatever you are moving in a game) moves up; you press the left arrow, and it moves to the left; you press the right arrow, and it moves to the right; and finally, if you press the down arrow, it moves down. Again, the setup of the board already looks like the arrow keys on a keyboard. If you don't have a keyboard with arrow keys, look at the shape of the WASD keys.

Also, here are the switch designators since they were asked for. This is my first project requiring this, so I hope the format is okay. Looking at the schematic editor and the code should provide the same information as this table, so if something is missing, you can look at my schematic image and the code.

| Switch | Net Label | RP2040 Pin (`U1`) | Code Pin | Paired LED | LED Resistor | Function (WASD/Arrow Mode) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`SW1`** | `BUTTON1` | `GPIO3/MOSI` (pin 11) | `D10` | **`D1`** (`LED1`) | `R1` | Left Arrow + `a` |
| **`SW2`** | `BUTTON2` | `GPIO4/MISO` (pin 10) | `D9` | **`D2`** (`LED2`) | `R2` | Down Arrow + `s` |
| **`SW3`** | `BUTTON3` | `GPIO2/SCK` (pin 9) | `D8` | **`D3`** (`LED3`) | `R3` | Right Arrow + `d` |
| **`SW4`** | `BUTTON4` | `GPIO28/ADC2/A2` (pin 3) | `D2` | **`D4`** (`LED4`) | `R4` | Up Arrow + `w` |

## Additionally, Try a Simon Says & Whac-A-Mole Game
I also made a Simon Says and whack-a-mole game that people can play if they want to stop using the device to play games! Although this is NOT the main purpose of this board, just in case, I will also explain these two games.
To play the Simon Says game: you watch an LED light up, and you press the buttons that correspond to the LEDs in the same order they lit up (basically it's a memory chain game like the grocery store or the picnic game (you can Google it if you haven't played it before), but you don't get to choose the items). So when you first start (level one), one LED lights up, and you press one button, but in the second round, two LEDs light up (the first LED that lights up is the same as level one and the second LED is new) and you press two buttons. And you have to keep the order of LEDs from level one to fifteen.
To play the Whac-A-Mole game: you watch an LED light up, and you press the button that matches the LED. What makes it harder is that your reaction window of one second decreases by 50ms each time.


## Programs Used
For this project, I used KiCad to make the board and Arduino IDE to code the board.

![picture three](imgs/code.png)

## Future!
Since I can change the code in the future, this can also be used to play different games. For example, some used this to play Morse code or guess-the-seconds type games!
The link I have at the end has a lot more ideas on the types of games you can do with this project.

## Workflow
I used the RP2040 because it is a microcontroller, so it acts like the brain of the PCB and allows there to be interaction. Basically, with programming, the device can behave differently based on the inputs. If I'm supposed to explain why specifically the RP2040, it is because I was following the linked tutorial — I am a beginner — I don't really know the best microcontroller to use for specific projects. I used resistors because they limit the current so the LEDs do not burn out. The overall workflow is: you press a button, the microcontroller detects the input, then it runs the code, and depending on the code, it will move the character in a direction on the computer or light up an LED on the PCB board.

## Final Note
I totally think that you should also try to make your own version of this since it was pretty fun to do.
Here is the link to the page I used: https://pathfinder.hackclub.com/
