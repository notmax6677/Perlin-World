# Perlin-World
 
Perlin-Noise based OpenGL program that depicts a primitive Minecraft-like world map.
 
<div align=center>
  <img src="perlin-world.gif" alt="Program Preview" width=500 />
</div>
 
I'd never really worked with perlin noise before this, so I wanted to do something small to get my head around it.
 
My end-goal back then was to make an OpenGL based minecraft clone from scratch, like the youtuber JDH did, and this was a step in that direction. I ended up actually doing it, so go check out [mc_clone](https://github.com/notmax6677/mc_clone) :)
 
## How it works
 
The map is a 160x160 grid, and every square gets a noise value between 0 and 1:
 
- **low** values are water
- **middle** values are grass
- **high** values are mountains
 
The exact value also decides how light or dark the square is, which is what gives the terrain its shading.
 
## Controls
 
Press `space` to generate another world.
 
## Building
 
You'll need a C++17 compiler. Run these from inside the `bin` folder, because that's where the program looks for its shaders.
 
**Windows** (with MinGW, GLFW is already included):
 
```bash
make
./main
```
 
**Linux** (with GLFW installed, on Ubuntu or Debian that's `libglfw3-dev`):
 
```bash
g++ -std=c++17 -I../include ../src/*.cpp ../src/glad.c -lglfw -ldl -o perlin-world
./perlin-world
```
 
Feel free to change the water and mountain levels in `src/headers/settings.hpp`, just remember to build it again afterwards.
 
## Credits
 
- [Reputeless' Perlin Noise library](https://github.com/Reputeless/PerlinNoise) generates the actual noise, I'm pretty much just visualizing it in a pretty way
- [GLFW](https://www.glfw.org), [GLAD](https://glad.dav1d.de) and [GLM](https://github.com/g-truc/glm)
 
