# Final Project Report

Caleb Mostyn, Noah Webb

## Problem Introduction

For this project our initial goal was to build a simple game similar to Wolfenstein 3D. Wolfenstein 3D utilized a very early, cheap technique for 3D graphics by rendering a 2D scene with simple raycasting. The 3D render of the scene is determined by the 2D rays within the scene, with the color and size of objects being dependent on what the rays hit. This allows for a 3D render without matrix operations, reprojections, rasterization, or other modern graphics techniques like 3D raycasting, as it only requires drawing primitive shapes such as lines, rectangles, or simple sprites. Our lofty end goal was to get a playable game that rendered in 3D using these techniques that included collision detection, enemies, and win/lose screens, all on the FPGA using a PS/2 keyboard and VGA out.

## Development Process and Design

The first step towards creating a project like this was understanding the base algorithm behind the 3D rendering. To do such, we use a high-level programming language to create a prototype of what we wanted the project to overall look and behave like. This allowed us to begin understanding the algorithm of our problem as well as begin thinking of how we may design it with the limitations of the FPGA. The prototype used JavaScript for much of the logic, such as the distance and color calculations, as well as player movement, and then a graphical JavaScript library, [p5js](https://p5js.org/), was used to simulate the VGA render. The prototype can be found [here](https://editor.p5js.org/mostyncr/sketches/fQl4LOKUc).

After having a better understanding of the problem, we moved on to the hardware. To begin the hardware implementation of the project, we aimed to start with just the 2D representation of the game, then use that to build up into the 3D render. The first step was getting anything at all drawn to the screen. For our purposes, the resolution and speed of the frame buffer VGA driver was not ideal. The limited number of pixels made drawing more complex shapes like our 3D render a limitation, as well as the necessary waiting involved with reading and writing from the on-board memory. Thus, we chose to make our design more parallel and less sequential for the rendering. For this, we just used the base VGA driver provided, using a sequential block to define the RGB output to the VGA based on logic driven by our design. Doing things this way, we needed to be able to define the color of everything that may be drawn as well as create conditional logic for when to draw it. This seemed daunting at first, and made it difficult to even get a few pixels on the screen, but once that logic was clearer, creating more complex shapes became easier.

We then worked progressively through making primitive shapes and objects through individual modules. These modules would take inputs corresponding to the object to be drawn as well as the currently drawn pixel x and y, and importantly would provide an output for whether or not that drawn pixel was a part of the shape we were drawing. We began with a square to be used for the player and the grid, and moved on to lines and the grid itself. The grid is defined by a "map" of bits corresponding to whether or not that position in the grid is a wall. This got us our initial grid representation of just black walls (Figure 1). The grid's definition provided an initial challenge as it required instantiating 64 square modules, as well as interpreting the output of all 64 of them in our rendering sequential always block where the RGB is defined. With some research, however, we were able to utilize the help of generative for loops to create each of the square modules, as well as define the if conditions for rendering each grid piece. This did not come easily, however, and required fighting through a multitude of compiler errors and complicated logic. 

We then updated our color scheme and drew the horizontal and vertical gridlines using a line module (Figure 2). Our intention with the line module was initially to draw the 2D rays being cast, similar to the prototype, but there was significant difficulty with rasterizing lines that did not line up exactly with the grid of pixels. We attempted to look into [Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm) but this proved more of a challenge than expected. That combined with the uncertainty the raycasting would be finished, we decided to leave the line implementation to essentially just vertical and horizontal line segments. Finally, with the grid, we wanted to represent walls of different colors, so updated the map definition to store the color of each grid square, with 0 representing no wall and then 1, 2, and 3 representing red, green, and blue walls respectively (Figure 3).

From there, it was just a matter of instantiating these modules and using our finite state machine to read in player input and decide how to manipulate the signals that controlled our primitive objects, such as the position of the player square being manipulated by our movement keys (Video 2). We originally intended to use PS/2 input, such as from a simple keyboard, but this also proved add a significant challenge without a readily available, already built solution, so we compromised on using the on-board controls instead of spending significant work researching and implementing the PS/2 protocol. Inputs initially proved somewhat difficult as we did not have a sophisticated FSM for limiting the amount of movement, so we intially had weird behavior due to movement occuring every clock tick. We landed on a design where the game spends a pre-determined amount of time waiting, reads in the player input, then handles it. What ended up feeling the best was updating the game state 100 times per second, or every 1/100th of a second.

We then moved on to player collision, which was simplified due to the simplistic square representation. A "move limiter" module was designed to sequentially check each of the four corners of the player once started, then output done and whether or not the current move is valid. If the move is valid, i.e. will not cause the player to enter a wall, the move is applied. To determine if a move was valid, we needed to know where the grid walls were. Since the square module the grid was built on was already provides wether or not a pixel belongs to a square, we simply consider a move not valid if one of the corners after moving will be inside of any of the grid squares corresponding to walls. Building this into our state machine inbetween reading the input and applying the move, we were able to limit the players movement (Video 3).

The player collision did result in some weird behavior, that after significant attempts at debugging, we ultimately could not fix, wherein vertical and horizontal movement within walls was allowed if the top left corner of the player did not collide with the wall. This happened despite the other corner's collisions appearing to work perfectly fine in every other case.

Finally, we attempted to work towards the final 3D rendering system, with some muxes for what view would be displayed. This, however, immediately provided us with some roadblocks. Since we had not already worked with floating or fixed-point numbers, we were limited in our calculations to integer values. We attempted an implementation of line-intersections based on some integer formulas, but this proved too challenging. Since this was integral to being able to produce the dynamic 3D render, and the timeline was approaching an end, we wanted to demonstrate the ability to that the render was possible. So, using the JavaScript prototype at a good looking position, we generated the height values of 640 rectangles, one for each pixel, as well as the colors they corresponded to. We then used a simple python script to convert that data into the instation of each of those rectangles with the square module. Rendering this with similar methodology to the grid, we were able to render that single frame of the 3D scene using just the FPGA (Figure 4). To designate this, we added a simple marker on the map for where to stand to understand the visualization, and with that concluded development (Video 4).

## Conclusion

Overall, this project allowed for us to tackle a unique and visually interesting problem while also demonstrating an ability to work with low-level digital systems and use them to design a system on the whole, and this report serves as a documentation of how we did that. Even though we didn't hit all of our targets, we still met more than our baseline goals, with some that looked good and functioned fairly well. We were able to build our simple 2D game with collisions, user input, and even an actually rendered 3D frame, all using the barebones of what is avaialable on the FPGA. Our development process had several ups and downs, but we worked through many of the issues we could, and made compromises to create a finished product where we couldn't, demonstrating it all incrementally along the development process. 

## Images

![Initial Grid Map](images/Initial_Map.JPG "Initial Grid Map")

Figure 1 - Dynamically Drawn Grid Map

*Image of on-board render of the 2D scene. Square modules were used to define the red player square as well as 64 grid squares for the map. A 64 bit number was hard-coded in to correspond to wall or not wall squares of the map. Wall squares were rendered black.*

![Grid Map With Color and Lines](images/Map_Single_Color_And_Lines.jpg "Grid Map With Color and Lines")

Figure 2 - Colored Grid Map with Gridlines

*Image of on-board render of the 2D scene. Grid module updated to instantiate horizontal and vertical lines at the grid's square boundaries. Updated background to black and walls to red color.*

![Multi-Color Grid Map](images/Map_With_Colors_And_Lines.JPG "Multi-Color Grid Map")

Figure 3 - Grid Map with Dynamic Coloring

*Image of on-board render of the 2D scene. Grid implementation was updated to include 2 bits for wall or not a wall, with 2'b00 corresponding to empty space, and then 2'd1, 2'd2, and 2'd3 corresponding to red, green, and blue walls.*

![Hard-Coded 3D Projection](images/3D_Projection.JPG "Hard-Coded 3D Projection")

Figure 4 - 3D Projection

*Image of on-board render of a single 3D frame. Rectangles are drawn corresponding to walls a 2D raycast intersects with, with rectangle height and color relative to distance to and color of the wall hit. Rendered with JavaScript prototype and converted to Verilog with Python script.*

## Videos 

### *The thumbnail images link to the videos.*

[![Full Demonstration](https://img.youtube.com/vi/j1iOETRh2jQ/0.jpg)](https://www.youtube.com/watch?v=j1iOETRh2jQ)

Video 1 - Full Project Demonstration

*Demonstration of the design programmed to the board. The video shows the visuals of the 2D view, the movement, collisions, and 3D projection.*


[![Directional Movement Demonstration](https://img.youtube.com/vi/XajOijlJ-2M/0.jpg)](https://www.youtube.com/watch?v=XajOijlJ-2M)

Video 2 - Directional Movement Demonstration

*Demonstration of the design programmed to the board. The video shows moving left and right with keys 3 and 0, and then up or down with key 1 and direction chosen with switch 0.*


[![Collision Demonstration](https://img.youtube.com/vi/1oNUA8BgFW0/0.jpg)](https://www.youtube.com/watch?v=1oNUA8BgFW0)

Video 3 - Collision Demonstration

*Demonstration of the design programmed to the board. The video shows move limiter module preventing the player from entering the walls of the level as they move.*


[![3D Projection Demonstration](https://img.youtube.com/vi/k4e6Z5dcoDo/0.jpg)](https://www.youtube.com/watch?v=k4e6Z5dcoDo)

Video 4 - 3D Projection Demonstration

*Demonstration of the design programmed to the board. The video shows the swapping from the 2D to 3D view, with the single, hard-coded 3D projection.*

## Citations

- VGA Driver from Dr. Peter Jamieson (vga_driver.v)
- Attempted Integer Line Intersection Test from Stack Overflow user [@Bojangles](https://stackoverflow.com/questions/21224361/calculate-intersection-of-two-lines-using-integers-only) (line_intersection.v)
- Line definition Module Written with Assistance from ChatGPT (line.v)
- Python Script for Raycast Hardcoding with Assistance from ChatGPT (raycast_hardcode.py)