---
layout: page
title: Ray Tracer
description: Interactive OpenGL ray tracer that renders spheres with lighting, shadows, and reflective bounces.
importance: 1
category: Personal Project
img: assets/img/projects/raytracer.jpg
img_alt: A scene rendered by the interactive ray tracer.
github: https://github.com/ARandomGuyTH/raytracer
---

This project is a real-time, GPU-based renderer written in C++ and GLSL. Instead of drawing a mesh for every object, it draws a full-screen quad and calculates the colour of each pixel by tracing a ray into a scene of spheres.

{% include figure.liquid loading="eager" path=page.img alt=page.img_alt class="img-fluid rounded z-depth-1" %}

## How a frame is rendered

The C++ application creates an OpenGL 4.6 window with GLFW and loads OpenGL entry points with GLAD. A frame loop updates elapsed time, handles input, updates the camera, refreshes the scene data, and draws a four-vertex triangle strip that covers the viewport. The vertex shader does little more than place this quad; the visible geometry is calculated per fragment in the ray-tracing shader.

Each fragment converts its window coordinate to normalized screen coordinates. The horizontal coordinate is adjusted by the viewport aspect ratio, then the camera's rotation matrix transforms the view-space direction into world space. That direction and the camera position form the primary ray for the pixel. Resizing the window updates the viewport and resolution uniform, so ray directions continue to use the current aspect ratio.

The CPU describes spheres using a centre and radius, RGBA colour, and material data such as specular exponent and reflectivity. Lights are represented by a type (ambient, point, or directional) and a position/direction plus intensity. Fixed-size arrays of up to 64 spheres and 64 lights are copied into OpenGL uniform buffers each frame; the shader reads these buffers when evaluating each ray. The example scene is assembled in C++, including a large-radius sphere used as a ground plane and a set of smaller spheres.

For each ray, the fragment shader tests the sphere equations and retains the closest hit in the allowed distance interval. At a hit it computes the surface point by evaluating the ray at that distance, then gets the surface normal by subtracting the sphere centre and normalizing. The shader's scene representation is deliberately simple: every ray loops over the sphere array instead of querying a spatial acceleration structure.

## Lighting, shadows, and reflections

Lighting is evaluated at the intersection point. Ambient lights contribute a constant amount; point lights use the vector from the hit point to the light, while directional lights use their supplied direction. The diffuse term is proportional to the cosine between the surface normal and light direction, so surfaces facing away from a light receive no diffuse contribution. A specular term raises the reflected-light/view alignment to a material-controlled exponent, producing a tighter highlight for larger exponents.

For non-ambient lights the shader casts a shadow ray from the surface. If it finds another sphere before reaching the light, the light is occluded and does not contribute. A small positive minimum distance prevents the shadow ray from immediately intersecting the surface it started on.

Reflectivity is handled as an iterative path rather than recursive GLSL function calls. At each hit the shader adds the locally lit colour weighted by the portion not reflected, then scales the accumulated contribution by the material reflectivity and continues from the hit point in the mirror-reflection direction. The loop is capped at 25 bounces. A ray that misses returns a vertical sky gradient, which becomes the remaining reflected contribution. This gives a basic recursive-reflection effect, but not general global illumination: there are no diffuse bounce paths, textured materials, or non-sphere primitives.

## Camera and current scope

WASD moves the camera using elapsed frame time, and mouse movement updates its orientation. GLFW's cursor is disabled so relative mouse motion can be used to rotate the view. The current scene and its sphere/light values are hard-coded in the C++ setup; adding an object type requires corresponding intersection and shading support in the shader. Because every pixel checks every sphere and shadow rays repeat the same search, rendering cost grows with both viewport size and scene complexity. The repository lists other shapes, textures, and optimization as future work.

[View the repository on GitHub](https://github.com/ARandomGuyTH/raytracer).
