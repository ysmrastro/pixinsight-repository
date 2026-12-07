---
layout: single
title: "Split Image Solver (discontinued)"
---

[日本語](../)

**Split Image Solver is no longer distributed.** The last versions are 2.0.2 (PixInsight 1.9.4 and later) and 1.2.0 (1.9.3 and earlier). They are no longer available from the update repository.

## If you have it installed

Installing StarPinWCS 3.1.1 or later through the update system removes an installed copy of SplitImageSolver during the update. If you did not install it that way, delete the `src/scripts/SplitImageSolver` folder inside your PixInsight installation and restart PixInsight. On macOS the usual location is:

```
/Applications/PixInsight/src/scripts/SplitImageSolver
```

After the restart, **Script > Astrometry > SplitImageSolver** disappears from the menu.

## What to use instead

- Images with a normal field of view: PixInsight's own **ImageSolver**
- Images with no position hint: **BlindSolver**, in PixInsight 1.9.6 and later
- Images that automatic solvers fail on: [StarPinWCS](../../manual-image-solver/en/)
