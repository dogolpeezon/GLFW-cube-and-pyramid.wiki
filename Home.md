Welcome to the GLFW-cube-and-pyramid wiki!
# GLFW-cube-and-pyramid
OpenGL GLFW Cube pyramid 

I intend to abract this into a graphics benchmark tool.. will change the rendering to shaders and test the gpu stats and print it to the screen. I'm working on adding all the libs to the download and create a bash script to run a install.

Build..

You can simply use the cmake file to compile the example.. 

 Download zip..
 
 cd /GLFW-cube-and-pyramid-master.zip/
 
 cmake build

May have to edit cmake libs and include to the deps/ directory. or apt-get install the libs then cmake should work if installed in same directories.

	libGL.so (usually provided by libgl1-mesa-dev)
	libglew-dev
    libglm-dev  
	libglfw3-dev
    libxrandr-dev 
    libxi-dev

I use Visual Studio Code IDE.. this has a cmake extension you can add to compile. Some people have used g++ compiler with all the GLFW libs linked.. IE: 

g++ main.cpp AnimManage.cpp Draw.cpp Keyboard.cpp -o glfw-Animation -lGLEW -lglfw3 -lGL -lX11 -lXi -lXrandr -lXxf86vm -lXinerama -lXcursor -lrt -lm -pthread -ldl -lGLU

but i prefer using the cmake.

Recourses..

http://antongerdelan.net/
https://travis-ci.org/danielunderwood/glfw-game-engine)
http://learnopengl.com
https://github.com/SonarSystems/Modern-OpenGL-Game-Engine

