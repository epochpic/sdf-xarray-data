# sdf-xarray-data

This repository contains the datasets used in the tests, tutorials and documentation. Each dataset is a zip file containing a single folder of the same name, which holds the `.sdf` output and, where available, the `input.deck` that produced it.

## Adding or updating datasets

Each [release](https://github.com/epochpic/sdf-xarray-data/releases) holds the complete set of zips as release files, and sdf-xarray downloads them from a specific release tag. Any change to the data, whether a new dataset or an updated one, is published as a new release. 

> [!IMPORTANT]
> In the following example we use the release tag name and version `v2`. When copying these command remember to change every instance of this to the current release's number + 1

### Prepare the zips

1. Download every zip from the latest release:

   ```sh
   gh release download --repo epochpic/sdf-xarray-data --pattern '*.zip'
   ```

2. Add or replace the zips you are changing. Each zip must contain a single folder with the same name as the zip, holding the `.sdf` files and the `input.deck` that produced them.

3. Add or update the dataset's row in the tables below, then commit and push.

### Release

Create a release with the next version tag (`v2`, `v3`, …), attaching **every** zip, not only the ones that changed:

```sh
gh release create v2 *.zip --repo epochpic/sdf-xarray-data --title v2 --notes "Add my_dataset"
```

`gh` uploads all the files before it publishes the release. Never replace the files of a published release: sdf-xarray caches each release's `registry.txt` and checks downloads against it, so changed files would fail that check for anyone with the old registry cached and silently change the data for everyone else.

### Automatically generated `registry.txt`

Publishing a release runs the [Attach registry](.github/workflows/registry.yml) workflow, which:

1. reads the SHA-256 hash that GitHub records for each `.zip` in the release, downloading and hashing any file that has none
2. writes them to `registry.txt` in [pooch](https://www.fatiando.org/pooch/latest/registry-files.html) registry format
3. attaches `registry.txt` to the same release.

It fails if the release has no `.zip` files. To run it again, for example after it failed, use the Actions tab or:

```sh
gh workflow run registry.yml --repo epochpic/sdf-xarray-data -f tag=v2
```

### Updating sdf-xarray to use the new release

In sdf-xarray, set `DATA_VERSION` in `src/sdf_xarray/download.py` to the new tag. If you added a dataset, also add its name to `DatasetName` in the same file. The `fetch_dataset()` function downloads the release's `registry.txt` the first time it is needed and caches each release in its own folder.

## Test datasets

Small runs, mostly unphysical, that each exercise a specific feature of the reader. They are used by the sdf-xarray test suite.

| Dataset | Contents |
| --- | --- |
| `test_array_no_grids` | Laser, QED and collisions run whose output includes arrays without a grid (`laser_x_min_phase`, `Random_States`) |
| `test_dist_fn` | Laser-driven electrons with a 3D `x_px_py` distribution function |
| `test_files_1D` | Three-species two-stream run (modified `twostream_deltaf` example) with `x_px` and `x_px_deltaf` distribution functions, and particle data in the `full` output |
| `test_files_2D_moving_window` | Electron plasma with a moving window at 2 × $10^{8}$ m/s |
| `test_files_3D` | Single electron species with grid and field output |
| `test_mismatched_files` | Dumps from different runs, so their job IDs do not match (no `input.deck`) |
| `test_missing_labels_and_units` | Energy and energy-angle distribution functions only, so the derived `grid_cpu_rank` mesh has fewer labels and units than dimensions |
| `test_two_probes_2D` | Laser-solid run with QED and collisions, five species, particle output and two electron probes (front and back) |

## Tutorial datasets

Small physical examples used throughout the sdf-xarray documentation. These are the best datasets for trying the package out.

| Dataset | Contents |
| --- | --- |
| `tutorial_dataset_1d` | Laser incident on an electron-ion plasma, with a `px_py` distribution function and an electron probe at x = 0; dumps every 5 fs up to 200 fs |
| `tutorial_dataset_2d` | Laser incident on a 1 keV electron-ion plasma; dumps every 10 fs up to 200 fs |
| `tutorial_dataset_2d_moving_window` | Electron and positron beams moving through background electrons, with QED enabled and a moving window at 2.98 x $10^{8}$ m/s; dumps every 1 ns up to 10 ns |
| `tutorial_dataset_3d` | Laser incident on an electron-proton plasma; dumps every 20 fs up to 100 fs |

## EPOCH workshop datasets

Output from the EPOCH workshop exercises, used by the 2026 workshop pages of the sdf-xarray documentation. As well as the `.sdf` files, each zip contains the exercise's reference plots and text output.

| Dataset | Contents |
| --- | --- |
| `1_1_drifting_bunch` | Electron bunch (10-11 µm) drifting through vacuum; dumps every 1 fs |
| `2_1_two_stream_instability` | Two counter-streaming species (`Left` and `Right`) with particle output and an `x_px` distribution function |
| `3_3_Gaussian_1d_laser` | Gaussian laser pulse ($\lambda$ = 1 µm) entering from `x_min` into vacuum |
| `3_5_Gaussian_beam` | Gaussian laser beam entering from `x_min` into vacuum |
| `4_2_self_heating` | 1 keV electrons at $10^{28}$ m$^{-3}$ showing numerical self-heating over 300 fs |
| `4_3_basic_target` | 5 µm thick electron-carbon slab ($10^{24}$ m$^{-3}$, 1 keV) |
| `4_4_momentum_distribution` | Three electron species loaded with a thermal, a drifting thermal and a user-defined momentum distribution |
| `5_1_probe` | Thin strip of 1 keV electrons crossing a particle probe at x = 4 µm |
| `5_2_subsets` | Electron-carbon slab with particle subsets (`Refluxers` and `Target`) |
