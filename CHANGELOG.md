# Changelog

The release notes for each version. Both distributions, `scene-verify-contract` and
`scene-verify`, carry one version, released as an annotated tag `vX.Y.Z` on `main` whose GitHub
release copies the version's entry. A contract change (the verdict shape or the validator's
rules) has a line here and a record in `docs/adr/` (`AGENTS.md`, binding rule 2).

## 0.4.2

- **Engine:** `interpenetration` measures penetration depth part against part. Each collision
  prim is its own collider in PhysX. Before this change, an object's parts were concatenated
  into one mesh, which is not one closed body, and its inside test counted empty space as
  solid: a chair tucked under a table read 0.9 m deep inside it.
- **Engine:** the signed distance behind `interpenetration` and `visual_collision_agreement`
  decides inside or outside a convex mesh of at most 4,096 faces by testing the point against
  every face's plane. The nearest face's normal had read a point level with a face's plane, but
  beside the body, as inside: two side-by-side rails 1 cm apart read 14 cm deep. It errs no
  other way, so interpenetration depths on convex parts can only fall and
  `visual_collision_agreement`'s phantom and clip values can only rise.
- **Engine:** a separately authored collider prim (guide purpose, or `collision`, `collider` or
  `convex` in its path) is measured as the shape PhysX collides, its `convexHull`,
  `boundingCube` or `boundingSphere` approximation, not as its raw mesh. SceneForge exports one
  `Collider/Hull_NNNN` prim per glTF mesh with `convexHull`, so a prim baking four table legs
  together collides, and now measures, as one hull.
- **Engine:** because a collider prim is measured as its `convexHull`, `visual_collision_agreement`
  now reads a concave part's hull bulge as phantom: a part whose hull reaches more than 1.5 cm
  beyond its visual surface fails where 0.4.1 passed it. An exporter that splits concave parts
  into convex pieces passes.
- Both changes were found on SceneForge's `friend-room-stray` scene of 2026-12-02. Its six
  failing pairs of movable objects, deepest 0.91 m, measure under the 3 mm threshold with both
  fixes. No contract change; the engine pins `scene-verify-contract==0.4.2`.

## 0.4.1

- **Licence:** both distributions are released under the Apache License 2.0. Each package
  carries the licence text and declares `license = "Apache-2.0"` (SPDX); the repository root
  carries the same text. Both distributions name Kinevera Robotics Ltd as author. Before this,
  no licence was chosen and all rights were reserved (scene-verify-0002).
- **Engine:** the signed distance behind `visual_collision_agreement` and the mesh-level
  penetration depth finds each point's closest triangle through per-size-class `cKDTree`s of
  triangle centroids, evaluating candidates in fixed-size batches, instead of trimesh's
  all-pairs `closest_point_naive`. The all-pairs query allocated points x triangles (about
  66 bytes a pair): 2,000 samples on a multi-million-face reconstruction asked for hundreds of
  GB and froze a 125 GB host. The new query needs only numpy, scipy and trimesh (no rtree or
  embree) and returns the same closest point, distance and triangle, ties included, so every
  measured value and verdict is unchanged. No contract change; the engine pins
  `scene-verify-contract==0.4.1`.

## 0.4.0

- **Contract:** `usd_sha256` is required in every `scene_verify/1` verdict: 64 lowercase hex
  characters, the SHA-256 of the exact USD file bytes the verifier opened. `parse_verdict`
  refuses a verdict without it, and `Verdict.usd_sha256` is a `str`. The schema stays
  `scene_verify/1`; every 0.3.0 reader accepts every 0.4.0 verdict (scene-verify-0001,
  amendment of 2026-11-08).
- **Engine:** the runner hashes the USD file before it opens the stage and refuses to write a
  verdict when the bytes differ after grading. `SceneVerifyReport.to_verdict_json()` and
  `dump_report` raise `ValueError` for a report without `usd_sha256`. The engine pins
  `scene-verify-contract==0.4.0`.
- **Install:** `README.md` installs both distributions from git by tag with a subdirectory,
  with no credential once the repository is public.

## 0.3.0

- The first version: the `scene_verify/1` contract with `parse_verdict`, and the engine with
  the generic runner `scene_verify.runners.usd_bundle`, moved from RoboEval
  (scene-verify-0001). `usd_sha256` is optional.
