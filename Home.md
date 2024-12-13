# Final Project Report

Caleb Mostyn, Noah Webb

## Problem Introduction

For this project our initial goal was to build a simple game similar to Wolfenstein 3D. Wolfenstein 3D utilized a very early, cheap technique for 3D graphics by rendering a 2D scene with simple raycasting. The 3D render of the scene is determined by the 2D rays within the scene, with the color and size of objects being dependent on what the rays hit. This allows for a 3D render without matrix operations, reprojections, rasterization, or other modern graphics techniques like 3D raycasting, as it only requires drawing primitive shapes such as lines, rectangles, or simple sprites. Our lofty end goal was to get a playable game that rendered in 3D using these techniques that included collision detection, enemies, and win/lose screens.

## Development Process

## Description of Design

## Results

## Conclusion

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

Video - Collision Demonstration

*Demonstration of the design programmed to the board. The video shows move limiter module preventing the player from entering the walls of the level as they move.*


[![3D Projection Demonstration](https://img.youtube.com/vi/k4e6Z5dcoDo/0.jpg)](https://www.youtube.com/watch?v=k4e6Z5dcoDo)

Video - 3D Projection Demonstration

*Demonstration of the design programmed to the board. The video shows the swapping from the 2D to 3D view, with the single, hard-coded 3D projection.*

## Citations

- VGA Driver from Dr. Peter Jamieson (vga_driver.v)
- Attempted Integer Line Intersection Test from Stack Overflow user [@Bojangles](https://stackoverflow.com/questions/21224361/calculate-intersection-of-two-lines-using-integers-only) (line_intersection.v)
- Line definition Module Written with Assistance from ChatGPT (line.v)
- Python Script for Raycast Hardcoding with Assistance from ChatGPT (raycast_hardcode.py)