# Raytracer Go Brrr 🚀

Raytracer Go Brrr is our fork of [TinyRaytracer](https://github.com/ssloy/tinyraytracer) by Dmitry V. Sokolov. It renders a scene with four spheres, three lights and a checkerboard floor. We want to see how much faster we can draw the same image on the CPU without changing a single pixel.

This is our group project for **194.189 Efficient Programs PR** at TU Wien (Winter 2026). It is written in C++17 and uses OpenMP for parallel rendering when available.

![The original scene with four spheres above a checkerboard floor](out.jpg)

## Why we chose TinyRaytracer

- **Unnecessary calculations.** The red rubber ball in the picture is opaque. The renderer still traces a ray through it, works out the color on the other side and multiplies it by zero. That ray can start another two rays of its own.
- **Memory layout.** To check whether a ray hits a sphere, we only need the center and radius. The original stores the whole material next to them. With four spheres this fits easily in the cache. We want to see what happens with thousands of spheres.
- **Uneven work.** A pixel showing the sky takes one ray. A pixel showing glass can take dozens. Two threads can finish their parts of the image at very different times even if we give them the same number of pixels.

## Features

Checked items are already in the original renderer. Unchecked items are what we plan to implement and test in this fork.

### Rendering

- [x] Render four spheres and a checkerboard floor at 1024 × 768
- [x] Calculate shadows, reflections and refractions
- [x] Save the rendered image as a PPM file
- [ ] Choose the scene and resolution from the command line
- [ ] Render the same arrangement of spheres with different materials
- [ ] Generate repeatable scenes with 64, 256 and 1,024 spheres

### Ray tracing

- [ ] Check the recursion limit before searching for the next surface
- [ ] Skip reflection rays when the material has no reflection
- [ ] Skip refraction rays when the material is opaque
- [ ] Stop a shadow ray as soon as something blocks the light
- [ ] Reuse the distance to the light when checking for shadows

### Memory layout and SIMD

- [ ] Calculate the surface normal and look up the material only for the closest hit
- [ ] Store sphere positions and radii separately from the materials
- [ ] Compare an array of spheres with separate arrays for x, y, z and radius
- [ ] Check which loops the compiler can vectorize on its own
- [ ] Test eight spheres at once with AVX2
- [ ] Handle the remaining spheres when the count isn't a multiple of eight

### Parallel rendering

- [x] Render pixels in parallel with OpenMP
- [ ] Compare static, dynamic and guided scheduling
- [ ] Measure how the number of pixels per chunk affects rendering time
- [ ] Compare rendering rows with rendering square tiles
- [ ] Measure how rendering time changes as we add threads

### Benchmarking

- [ ] Time rendering separately from scene setup and writing the image
- [ ] Count rays and sphere tests for each scene
- [ ] Measure each optimization on its own and then all of them together
- [ ] Record the individual timings and report the median and spread

### Correctness tests

- [ ] Compare every pixel with the reference image and report any differences
- [ ] Check rays that start inside a sphere or just touch its surface
- [ ] Check that an object behind a light casts no shadow on the point in front of it
- [ ] Compare scalar and SIMD results with 7, 8 and 9 spheres
- [ ] Check that different thread counts and tile sizes produce the same image

### Nice to have

These come at the end if we have time.

- [ ] Group spheres in a bounding volume hierarchy (BVH) so a ray can skip whole groups
- [ ] Measure how many frames it takes to recover the cost of building the tree
- [ ] Render a scene with 10,000 spheres

## How it works

```
tinyraytracer.cpp
├── main                    sends a ray through each pixel and writes the image
├── cast_ray                works out the color a ray sees
├── scene_intersect         finds the closest hit on the floor or a sphere
└── ray_sphere_intersect    checks one sphere and returns the distance to it
```

For each pixel, the original renderer asks two questions.

1. **What does the camera see?** If the ray misses everything, the pixel gets the sky color. Otherwise, the nearest surface tells us which material we hit.
2. **How much light reaches that surface?** A ray towards each light checks whether anything blocks it. Two more rays follow the reflection and refraction. The material decides how much each color contributes.

Both extra rays go back through [the same function](https://github.com/ssloy/tinyraytracer/blob/ce6b7852b7de11d485c017e16a9b990b94a66322/tinyraytracer.cpp#L106-L125). The camera ray starts at depth 0. At depth 5 the function returns the sky color.

## Building and running

You need CMake 3.13 or newer and a C++17 compiler. OpenMP is optional. On Linux, start in the repository root.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build
cd build
./tinyraytracer
```

The program writes a 1024 × 768 image to `out.ppm` in the current directory. The policy setting lets CMake 4 configure the original build file.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for branch names, commit messages, how to compare rendered images and what to include in a pull request.

## Status

Work in progress. The checklist under [Features](#features) shows what works so far. The [project plan](PLAN.md) covers who works on what and how we'll measure the results for the presentation on 11 January 2027.

The original [tutorial](https://github.com/ssloy/tinyraytracer/wiki) explains the renderer step by step. TinyRaytracer is distributed under the [WTFPL](https://en.wikipedia.org/wiki/WTFPL).
