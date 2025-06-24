The windows are what get drawn to and displayed on. The rely on GLFW and OpenGL to draw and use ImGui for the gui elements. 

The base window has overridable functions for ease of use:

Initialization and destruction: 
* Init - Creates and initializes the GLFW window, ImGui context, and sets the callback functions
* CleanUp - Shuts down and destroys the ImGui context
* Destroy - Destroys the GLFW window

Updating callbacks:
* IdleCallback - For window logic to be performed each frame
* DisplayCallback - For displaying and display logic to be performed each frame
* Begin - Called at the beginning of DisplayCallback, ensures that the window is initialized, shouldn't be closed, set the current contexts to the window and ImGui, clears the frame buffer, and begins a new ImGui frame
* End - Called at the end of DisplayCallback, renders and ends the ImGui frame and swaps window buffers

* Callbacks for window/framebuffer resizing, key pressing, char set, mouse button pressing, cursor moving, and scrolling

Currently there are 3 types of windows:
1. The selection window meant as an introductory window which will allow the user to specify which renderer mode they would like to use and specify the settings. 
2. The image window which can display an image either from an image file or from an array containing image data for displaying generated images. It has options for resizing and saving the user generated images.
3. The offline renderer window which currently displays the rendered image, as it renders, and shows information about the render settings. It also allows the user to save the image, at any point in the rendering process. 