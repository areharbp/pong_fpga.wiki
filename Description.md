# Objective
For this project, we decided to create a replica of the old Atari game Pong on an Altera DE2-115 FPGA. In order to do this, we needed to figure out how to display the game using a VGA port on a monitor, retrieve input from a PS/2 keyboard, use a finite state machine, as well as internally keep track of collisions.
# Features
- Two-player pong
- Output to a VGA monitor
- Input using a PS/2 keyboard
- Collisions are tracked to account for proper bouncing of the ball
- Score is tracked on the board itself using a 7-segment display
- The game will stop when one player reaches 7 points, and color the boundaries and ball the color of the winning player
- Players are color coded
# How it works
The project module calls the module gridcolor, which first sets up the data and clock cycles for the VGA port. It then reads data from the PS/2 port, and using that information, moves the two paddles accordingly. The next module, space, creates the starry background seen in the display of the game. This is done using the same mechanics as the ball itself, but at a much higher speed and disregarding any collisions. Next, the program uses the module ball_location to track the location of the ball, handle collisions, and detect if there has been a goal.
There is a state machine that handles the stages of the game. It starts by randomly determining the direction of the ball, and enters either of the two states that represent the advantage of one of the players. The advantage being that the ball will go towards the player that was scored on last turn. Next, it moves into the main phase of the game, where the ball and paddles move. A goal is represented by a state for both players, and lastly, when one player reaches 7 points, there is a win state for both players.
# Conclusion
We learned a lot about designing digital logic, specifically in Verilog. The code made used a finite state machine to track score, VGA, and a keyboard. The score was tracked using a counter, and the majority of the project was done using original code.
# Citations
The module vga_time_generator, ps2_keyboard and the inputs section of module pong2 were obtained from Altera’s product cd using the Synthesizer project. All other code was created ourselves.
![](https://github.com/areharbp/pong_fpga/blob/master/IMG_6094.JPG?raw=true)
![](https://github.com/areharbp/pong_fpga/blob/master/IMG_6095.JPG?raw=true)
![](https://github.com/areharbp/pong_fpga/blob/master/IMG_6096.JPG?raw=true)
![](https://github.com/areharbp/pong_fpga/blob/master/IMG_6097.JPG?raw=true)
![](https://github.com/areharbp/pong_fpga/blob/master/IMG_6098.JPG?raw=true)

[Video](https://drive.google.com/open?id=1rMQje90BbMW_cf_Ye1IEvuvHbYrkoYHv)