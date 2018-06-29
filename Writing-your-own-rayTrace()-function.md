C-ray is built such that a new raytracing algorithm can be a drop-in replacement. Here's some pointers on getting started.

Your custom raytracing function takes two parameters. A light ray, and a scene:

struct color rayTrace(struct lightRay *incidentRay, struct world *scene) It then returns a color corresponding to that pixel.

The renderThread in renderer.c runs on multiple threads, and sets up the light ray, and passes it to the function you write. This call happens at renderer.c:386

Note: Currently there are two default renderers. rayTrace() is the original algorithm I wrote starting in 2015, and newTrace() is a new recursive, more modular algorithm that I hope to expand into a full PBR path tracer eventually.

When writing your own algorithm, either replace one of the existing ones, or write your own into raytrace.c and edit the function call on renderer.c:386

Use the built-in intersection checks in your algorithm:

rayIntersectsWithNode() takes the kd-tree root of an OBJ, a lightRay, and an intersection struct. It returns true if intersected, and sets useful shading information into the given intersection struct. This function uses the kd-tree acceleration structure to minimize the amount of intersection checks.

If you do want to check for an intersection on a primitive (Without acceleration structure), use rayIntersectsWithPolygon(). It takes a lightRay, a poly, current t value, a surface normal and a UV coordinate. Returns true if intersected, and sets the surface normal and UV to the given pointers.

For spheres, we have similar functions: rayIntersectsWithSphere() takes a lightRay, a sphere and the current t value, and returns true if intersected.

rayIntersectsWithSphereTemp() is a newer function that sets shading information into a given intersection struct, just like intersectsWithNode. It uses rayIntersectsWithSphere internally.