# Paper A: flat-background numerical evidence

Source code, historical numerical runs, certificates, diagnostics and superseded attempts extracted intact from the public Paper A pipeline.

## Provenance and scope

Original pipeline commit: `1427302bf14c7bb366e6836d31ca90cb8f50fcd6`.
Original path: `data/raw/paper-a-20261114/flat/NUMERICAL`.
All 113 files are preserved byte-for-byte. SOURCE_MANIFEST.json records their SHA-256 hashes and lengths computed on Linux before relocation. Failed and superseded attempts remain part of the evidence.

Exploratory floating-point results and outward-Arb background predicates are distinct: this extraction does not upgrade either into a new spectral certificate or general physical result. No scientific campaign was rerun for the migration.

## Reproduction dependencies

Use Linux. Historical wrappers in NUMERICAL/src specify `/usr/bin/python3.14`. `flatcount.py` uses Python standard-library modules. `certify_flat_background.py` and `certify_family_COPY_UNMODIFIED.py` require python-flint; the recorded certificate wrapper specifies version 0.9.0 at `~/research-runtimes/protocol406-python-flint-0.9.0` through PYTHONPATH. That external runtime is not bundled here. Original execution records preserve commands, parameters and environment information; run1 retains its frozen source under src/superseded.

The wrappers write a jobs directory beside their source. Reproduce in a disposable Linux checkout and keep new outputs separate from the historical evidence. The legacy wrappers and paths are preserved, not silently modernized. This package has been checked for byte identity and Python syntax after extraction; that is not an end-to-end scientific reproduction.

## Paper A integration

The public pipeline pins this repository at `datasets/flat-background-numerics`. Initialize it with:

```sh
git submodule update --init datasets/flat-background-numerics
```

The pipeline's old NUMERICAL path is a compatibility symlink to the initialized checkout. Published Git history and the original collection manifest are retained.
