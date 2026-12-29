# Contributing to Raytracer Go Brrr

## Branches

Create a branch from `main` and open a pull request back into this fork. Don't push directly to `main`. When opening the PR, check that the base repository is `sn0wqt/raytracer-go-brrr`. GitHub also lets you target the original TinyRaytracer repository.

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feature/` | New features | `feature/configurable-scenes` |
| `perf/` | Performance experiments | `perf/skip-zero-weight-rays` |
| `fix/` | Bug fixes | `fix/shadow-behind-light` |
| `test/` | Adding or updating tests | `test/simd-remainder` |
| `chore/` | Build and tooling changes | `chore/cmake-targets` |
| `docs/` | Documentation changes | `docs/project-readme-and-plan` |

Keep a branch to one topic. If we change the sphere layout and add AVX2 in the same step, we can't tell how much each change helped. Measure the new layout with the scalar loop first.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). The scope is optional. If the commit belongs to an issue, add its number at the end.

```text
perf(shadows): stop at the first blocker
fix(simd): ignore unused lanes in the last batch
test(render): compare images across thread counts
docs: add the project plan
```

Write the description in lower case and start with a verb. Split unrelated changes into separate commits.

## Before opening a pull request

For changes to the renderer, build and run both versions with the [same release settings](README.md#building-and-running). Keep their outputs separate. Each run writes `out.ppm` in the working directory and replaces the previous image.

On Linux, you can compare two builds of the original scene like this. Run it from the repository root with the unchanged executable in `build/before/` and the new one in `build/after/`.

```bash
(
  set -eu
  images=$(mktemp -d)
  echo "Images saved in $images"
  for version in before after; do
    mkdir "$images/$version"
    exe="$PWD/build/$version/tinyraytracer"
    (cd "$images/$version" && "$exe" && test -s out.ppm)
  done
  cmp "$images/before/out.ppm" "$images/after/out.ppm"
)
```

A successful `cmp` means both files are byte for byte identical. If they differ, check the PPM headers and find the first differing pixel. The JPEG in the README is only a preview.

For a docs change, check the links, examples and Markdown preview.

## Adding an optimization

1. Pick a question. For example, how many sphere tests do we save by stopping at the first object between the surface and a light?
2. Write down what you expect and why. Pick a scene where it should help and one where it might make no difference.
3. Keep a version without the change. Compare the images before measuring. Add a test for the case most likely to go wrong.
4. Follow [How we measure](PLAN.md#how-we-measure). Count rays and sphere tests separately from timing the renderer.
5. Put the commands, machine, compiler flags, scene, resolution, thread count and raw timings in the PR or link to them. Name both versions and say what the timer includes.
6. Explain what happened, even if the change made things slower. A failed experiment is worth presenting. We can keep the measurements without merging the slower code.

## Code rules

- Keep the renderer buildable with C++17. Discuss new dependencies with the team first.
- Keep a scalar path for machines without AVX2. Check that the scalar and vector versions pick the same sphere when two hits are equally far away.
- For shadows, test a blocker before the light, one behind it and a clear path. For SIMD, test 7, 8 and 9 spheres. For tiles, use a resolution that leaves a partial row and column.
- Keep the camera, materials, recursion limit and lighting the same for both runs. If a change trades image quality for speed, report it separately.
- Explain unusual code where it matters, for example why a comparison is strict or why the last vector needs a mask. Leave out unused helpers and commented-out versions of the loop.
- You should be able to explain every change you submit, including code suggested by an AI tool. Check its assumptions and reproduce its measurements.

## Reviews

- Every PR needs one approval from another team member.
- Check the diff and the output. For performance claims, check that the two runs do the same job and that the stated speedup follows from the timings.
- Resolve review comments before merging. The author merges the PR and deletes the branch.
