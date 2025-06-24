A scene is a collection of scene objects, a camera, and an Embree RTCScene. Its collection of scene objects is broken down into collections of renderable objects, and light sources, which are further separated by the type of light source, currently only point lights and directional lights. 

It contains methods to cast a ray into the scene, either by an origin and direction of the ray, or an (x, y) position in the image to be passed to the camera to find the corresponding origin and direction through the camera's view. 

# Scene Objects
A basic scene object contains only a name, transformation matrix, and if it is visible. 

## Renderable objects
A renderable object is an object which can be intersected by cast rays and has a material. It requires that it has some geometry and material

## Lights 
A light is a simple object which simply has a color

### Point light
A point light is an infinitesimally small light so it simply has a position

### Directional light
A directional light is a light coming evenly at all points from a direction

## Camera
A camera is defined by a look from position, look at position, an up direction, and a vertical field of view. 