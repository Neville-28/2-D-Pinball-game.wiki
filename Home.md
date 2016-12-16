Welcome to the 2-D-Pinball-game wiki!

Modified by Jingyu Liu & Yezhou Ni

This is the final report about our project.
In this project we build a game based on our interests. This is a game that one player control the direction to avoid hit by the falling block.

1 Background
At first we know how to show colors and squares in the screen. However we don't know how to build the whole project by using the VGA. So our may problem is to design a VGA by verilog and the that VGA can work correctly.
So we search online to learn how to design a VGA on the Quartus two. 

2 Instruction
In this VGA game. We first try to show the background through VGA to the screen. After we modified the model VGA we get our background work. Then we gonna build some squares and rectangles. We build a basic rectangle and let it  move by using the button KEY1 AND KEY0. The KEY1 moves the square left and the KEY0 moves the square to right. Next we build squares and make them fall from the top of the screen. Then we want to build the logic between the rectangle and the squares.  This is a game that we want to let the rectangle avoiding touch the squares. The player should think himself as the rectangle and should not touch the squares falling from the "sky". The squares with different speed. So be aware of the squares from the both sides because with  the different speeds. You may avoid a square but touch another one. Each time we change the computer to edit the program, the right side always out of boundary even the screen show its size is 1024*1280. We tried many ways but still not work. Then we try to limit the range distance of moving of our paddle. And we get succeed.  On our FVGA the switch17 is enable signal.
 

3 Win-or-Lose
Based on the time. We haven't add the score system to the game. But when you touch a square, the rectangle will return the middle. 
The game is to let people try play for longer and longer time. We try to build a counter for how long you can hold on.  We build a counter and actually can show the number on the VGA, however when we put the model of our counter into the main program, the VGA will corrupt. This problem we will try to fix in the future. 

4Citation:Modified based on the VGA searched online https://github.com/mstump/verilog-vga-controller
                                                    
 http://fpga4fun.com/PongGame.html