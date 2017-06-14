In order to be able to run the codes in the repository, you need to have [PyOpenGL](http://pyopengl.sourceforge.net/) and [PyGame](https://www.pygame.org/news) libraries installed. Some of the scripts require additional libraries. The list of requirements is given for each script directory.

[PyOpenGL and PyGame](#installing-pyopengl-and-pygame)

## Installing PyOpenGL and PyGame

The easiest way to install PyOpenGL and PyGame is using command line and pip command. To install all necessary libraries use: 

    pip install PyOpenGL PyOpenGL_accelerate pygame

Additional ways to download and install [PyOpenGL](http://pyopengl.sourceforge.net/) and [PyGame](https://www.pygame.org/news) libraries are shown on respective pages. Depending on the project, you will either require newer version of OpenGL (v4), or the older version will be sufficient (v2). Note that same older graphics carts can't handle newer version of OpenGL. If your code is not running properly and no error was thrown, make sure your graphics card support given version of the OpenGL. By installing latest PyOpenGL library, you will be able to work in all available version of OpenGL