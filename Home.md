Objective
For this project, we decided to create a replica of the old Atari game Pong on an Altera DE2-115 FPGA. In order to do this, we needed to figure out how to display the game using a VGA port on a monitor, retrieve input from a PS/2 keyboard, as well as internally keep track of collisions.
Features
- Two-player pong
- Output to a VGA monitor
- Input using a PS/2 keyboard
- Collisions are tracked to account for proper bouncing of the ball
- Score is tracked on the board itself using a 7-segment display
- The game will stop when one player reaches 7 points, and color the boundaries and ball the color of the winning player
- Players are color coded
How it works
The project module calls the module gridcolor, which first sets up the data and clock cycles for the VGA port. It then reads data from the PS/2 port, and using that information, moves the two paddles accordingly. The next module, space, creates the starry background seen in the display of the game. Next, the program uses the module ball_location to track the location of the ball, handle collisions, and detect if there has been a goal.
Conclusion
Included is a description of the project, included features, as well as a rudimentary description of how it functions.
Citations
The module vga_time_generator, ps2_keyboard and the inputs section of module pong2 were obtained from Altera’s product cd. All other code was created ourselves.
Images

![test](https://drive.google.com/open?id=0BwVwAQIGn_41Z3FucTZQZWRyZnZ1MW85TDB2aXBEazhWaUdB)
![](https://drive.google.com/open?id=0BwVwAQIGn_41SUYwdHdoQkJNMmpRWUYxYXkxU0xpU1hlcFBv)
![](https://drive.google.com/open?id=0BwVwAQIGn_41R2pfbkxfZHRIMGd2T29LZ09FbWwxbjJTbXlr)
![](https://drive.google.com/open?id=0BwVwAQIGn_41NVpKN09IT2I4ZnRkQ3Fudm1PUWFUbUFUOFhF)
![](https://drive.google.com/open?id=0BwVwAQIGn_41NGY1eVdtV0JtOFc0SXdLNUtsQlEwajZxcnVV)