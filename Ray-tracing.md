Currently ray tracing is handled by [Embree](https://www.embree.org/index.html). Its RTCScene object is wrapped in Scene, its RTCRayHit structure is wrapped by Intersection, and its geometry objects are also wrapped. The goal in the future is to also create my own ray tracing backend, so all objects that rely on Embree types were created with that in mind which is why the Embree objects are wrapped in this way. 

# Geometry
Geometry is simply defined by a geometry id to be able to later identify which geometry was intersected by the rays. 

EmbreeGeometry is an abstract type which requires geometry types to define and bind geometry to the Embree device and scene. 

The current supported geometry types are triangles, defined by 3 vertices, spheres, defined by a center position and a radius, and cubes, defined by positions of 2 opposite corners. 

# Intersection

Intersections contain their origin position, direction, hit position, object normal at their hit position, t representing the length before hitting the object, and an id to the hit object. 

When firing rays, there is a minimum t value of 0.001 to prevent rays from hitting the same surface they are originating from, and if they hit nothing, t is set to infinity, and the id is -1. 