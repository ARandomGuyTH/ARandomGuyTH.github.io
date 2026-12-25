---
layout: page
title: Ray Tracer
description: Interactive OpenGL ray tracer that renders spheres with lighting, shadows, and reflective bounces.
importance: 1
category: Hackathon
img: assets/img/projects/raytracer.jpg
img_alt: A scene rendered by the interactive ray tracer.
github: https://github.com/ARandomGuyTH/raytracer
---

This project is a real-time, GPU-based renderer written in C++ and GLSL. Instead of drawing a mesh for every object, it draws a full-screen quad and calculates the colour of each pixel by tracing a ray into a scene of spheres.

{% include figure.liquid loading="eager" path=page.img alt=page.img_alt class="img-fluid rounded z-depth-1" %}

## How a frame is rendered

The C++ application creates an OpenGL window with GLFW, loads OpenGL entry points with GLAD, and keeps track of the camera and viewport. It describes each sphere with a centre, radius, colour, and material values, and each light with a type, position or direction, and intensity. These arrays are uploaded to the GPU in uniform buffers along with the camera position and view rotation.

The vertex shader draws a screen-covering quad. In the fragment shader, each fragment's screen coordinate is converted into a ray direction. The shader tests that ray against the scene's spheres, keeps the nearest hit, and uses the hit position and surface normal to calculate the pixel colour.

## Lighting, shadows, and reflections

At a hit point, the shader combines ambient illumination with diffuse lighting and a specular highlight. For point and directional lights it also traces a shadow ray: if another sphere blocks the light, that light does not contribute to the surface.

Reflective spheres launch another ray in the reflection direction. The shader accumulates the local surface colour and the reflected result according to the material's reflectivity, repeating up to its recursion limit. If the ray misses the scene, a sky gradient supplies the background colour.

## Camera and current scope

WASD moves the camera and mouse movement rotates it. The scene and its sphere/light data are currently set up in the C++ application; the renderer's intersection code is sphere-based. The repository lists support for other shapes, textures, and performance improvements as future work.

[View the repository on GitHub](https://github.com/ARandomGuyTH/raytracer).
