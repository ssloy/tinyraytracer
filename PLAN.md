# Raytracer Go Brrr plan

This is our internal plan for what we want to optimize, in what order and who works on each part. The [README](README.md) explains how the ray tracer works.

**Presentation:** Monday, 11 January 2027.

## Timeline

We start with a shared benchmark so all three of us can compare our changes against the same renderer. We want the measurements done by 7 January and keep the last three days for slides and rehearsal.

| When | What | Done when |
|---|---|---|
| 29 to 30 Dec | Keep the original renderer as a reference. Agree on the scene format, timing code and image comparison. | All three of us can run the same command and get the same image on the same machine. |
| 31 Dec to 4 Jan | Work on the three parts below. Start with one change each. | Each of us has a before and after measurement and has checked the output. |
| 5 to 7 Jan | Combine the changes and repeat the measurements on one machine. | We can explain which changes helped on their own and which still helped together. |
| 8 to 10 Jan | Prepare the slides and rehearse together. | We can show the images, code and timings even if the live run fails. |
| **11 Jan** | Presentation | |

## Who works on what

Proposed split. We set up the reference, scenes and measurements together first.

| Member | Parts |
|---|---|
| Asaad | Ray traversal, reflection and refraction, shadow checks. |
| Lucas | Sphere data layout, compiler vectorization and SIMD. |
| Bugeon | OpenMP scheduling, thread scaling and rendering in tiles. |

### Asaad

Start in `cast_ray`. Count how many rays the original traces for the red rubber ball. Skip reflection and refraction independently when their weight is zero. Try moving the depth check before the scene search as a separate change.

For shadows we only need to know whether something blocks the light. Stop at the first blocker. Check that a sphere behind the light casts no shadow and that the checkerboard still counts.

### Lucas

Start with the sphere loop in `scene_intersect`. Finding the closest sphere only needs its center and radius. Try looking up the material and calculating the normal once we know which sphere won.

Compare the original layout with separate arrays for x, y, z and radius. Measure the scalar loop first, then see what the compiler vectorizes. If the machine supports AVX2, try eight spheres at a time. Test 7, 8 and 9 spheres so we catch mistakes in the last batch.

### Bugeon

Start with the OpenMP loop in `main`. Compare the default schedule with workers picking up chunks of pixels as they finish. Try a few chunk sizes and compare rows with square tiles. Check the edges with an image size that doesn't divide evenly into tiles.

Measure one thread first, then increase the thread count. Record how many threads actually ran. Repeat after we combine the changes, since skipping rays changes how much work each pixel takes.

## What we agree on first

- Keep [the original version](https://github.com/ssloy/tinyraytracer/tree/ce6b7852b7de11d485c017e16a9b990b94a66322) available. Once we can load different scenes, check the unchanged algorithm against the original four spheres. Use that same algorithm as the reference for larger scenes.
- Asaad and Lucas both touch intersection code. Agree on two functions before splitting up. One returns the closest object and its distance. The other checks for a blocker between a point and a light. Lucas handles the sphere data and closest hit. Asaad handles the shadow query. Bugeon can change the pixel loop independently.
- Use the same 64 sphere positions twice, once with mostly opaque materials and once with mostly glass. Add 256 and 1,024 spheres for the layout tests. Keep the camera, lights and resolution fixed when comparing sphere counts.

## How we measure

1. Write down what we expect to get faster and why. Change one thing at a time.
2. Compare the rendered pixels against the reference before timing. If they differ, find out where and why. Keep failed attempts for the presentation.
3. Use the same release build settings, machine, scene and thread count for both versions. Warm up first, alternate the runs and report the median and spread over at least seven runs. Measure rendering separately from setup and writing the image.
4. Divide the old time by the new time to get the speedup. Keep the raw times, commands and compiler flags with the results. Count rays and sphere tests in a separate run so the counters don't affect the timings.
5. Measure the combined version again. Two changes can save the same work, so we can't multiply their individual speedups.

## Nice to have

If the main experiments are ready by 7 January, try grouping spheres inside bounding boxes and add a scene with 10,000 spheres. A ray that misses a box can skip the entire group. Measure the time to build the tree separately and show whether it pays off for a single frame.

## Presentation

Start with the original image and follow one pixel on the rubber ball. Each of us shows a small piece of code, what we expected and what we measured.

- Asaad shows which rays disappear when we skip the two colors that get multiplied by zero.
- Lucas shows how we lay out eight spheres in memory and compares the scalar and SIMD versions.
- Bugeon shows what happens when one thread gets mostly sky and another gets mostly glass.

Include one idea that didn't work as expected. Finish with the combined result next to the original at the same resolution and thread count.

## How we work

- Branch off `main` and open a PR. One teammate reviews it before merging.
- Include the scene, how to run it, what changed in the output and the timings in each optimization PR.
- Tell the others before changing a shared function so we don't all rewrite the same loop.
