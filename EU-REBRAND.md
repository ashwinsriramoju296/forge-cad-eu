# forge-cad-eu

EU rebrand of [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD), the parametric
3D CAD modeller for mechanical design, BIM and FEM work.

- Upstream: FreeCAD/FreeCAD
- Upstream licence: LGPL-2.1 (verified through the GitHub licence API on 2026-12-24)
- Our licence: LGPL-2.1, unchanged. This fork stays open and public.
- Copyright and author notices stay as they are in `LICENSE` and in every source header.
  We add no restriction and we do not relicense.

## What is this for

A headless CAD service for design review in aerospace and marine engineering work:
make a model, run a parametric study, export STEP and mesh, all inside a container
that a pipeline can call.

## What we changed

1. Added `Dockerfile.headless`: a Debian based image that builds FreeCAD from this
tree
   with the CAD, FEM and mesh workbenches, then runs it without a display.
2. Added this notice.

Code changes to the workbenches stay under LGPL-2.1 and are published here, as the
licence requires.

## Build

```bash
docker build -f Dockerfile.headless -t forge-cad-eu .
docker run --rm forge-cad-eu FreeCADCmd --version
```

The image is large (FreeCAD plus OpenCASCADE). Plan on 6 to 8 GB of disk.
