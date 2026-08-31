# PP-hdri

Sky and environment maps for the PlotPointe Addon Suite.

This repository holds no code. It exists so the suite's Lighting tool can
download dome HDRIs on demand instead of shipping a gigabyte of images inside
the add-on.

## What is here

Every file is attached to a **release**, not committed to the tree — see
[Releases](../../releases). The current set is `hdri-1`: 31 maps, each at 2K
and 4K, 62 files totalling about 0.84 GB.

You do not need to download anything by hand. Open **PP Lighting** in Blender,
set the environment to **Dome**, pick a sky, and press **2K** or **4K**. The
add-on fetches the file, checks it against a SHA-256 recorded in its catalogue,
and puts it in your HDRI library folder.

## Licence

All maps are from [Poly Haven](https://polyhaven.com) and are **CC0** — public
domain, no attribution required, redistribution permitted. That is why they can
be mirrored here at all, and why this repository is public: the add-on
downloads them without credentials.

Poly Haven is funded by its patrons. If these are useful to you, consider
[supporting them](https://www.patreon.com/polyhaven).

## Why mirror at all

Poly Haven's own download URLs are derived paths, not a stable contract —
asset slugs get renamed and the layout has changed before. The add-on tries
three sources in order:

1. this mirror
2. the Poly Haven API, re-resolving the current path for the asset
3. the direct URL recorded when the catalogue was built

So a rename upstream costs nothing, and an outage upstream costs nothing while
this mirror is up.

## Adding to the set

Files are named `<dome>_<res>.hdr` and must match the `file`, `bytes` and
`sha256` entries in `modules/lighting/domes.json` in the suite repository.
Change one without the other and the download will be rejected as a checksum
mismatch — which is the point.
