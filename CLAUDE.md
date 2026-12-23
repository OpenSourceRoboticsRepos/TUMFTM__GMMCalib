# CLAUDE.md

GMMCalib (IROS 2024): target-based extrinsic calibration of two LiDARs. All frames of both sensors are
registered jointly to one Gaussian mixture (EM, after JRMPC by Evangelidis and Horaud); the sensor-to-sensor
transform follows from the per-frame transforms. Python, CPU only. CADCalib (April 2026) is a later addition
that starts the mixture from a CAD model; it is not in the paper.

## Build and run

```bash
docker build -t gmmcalib:latest -f docker/Dockerfile .
docker run --rm -e RERUN=OFF gmmcalib:latest          # data/ with config/config.yaml, 100 EM iterations
```

Output: `output/gmmcalib_result.pkl` (`[T_calib, centres]`) and `metrics.txt`, both relative to the working directory.
`metrics.txt` holds absolute values of the calibration itself, not errors.

## Architecture (`src/`)

- `gmmcalib.py`: entry point. `calibrate()` builds the views, starts from a 0.5 m cube of 444 centres at a fixed
  position (9.8, 4.75, 0.38), runs EM, averages `inv(T_2) T_1` over the frame pairs.
- `data_loader.py`: reads `sensor_{1,2}/{1..n}.pcd`, applies the mount of the config, crops to `min_bound`/`max_bound`.
- `gmm_base.py`, `gmm.py`: EM loop and isotropic mixture (current GMMCalib). `cad_calib.py`, `cad_model.py`,
  `gmm_initialization.py`: CADCalib.
- `modelgenerator.py` (`jgmm`): the original 2024 implementation, no longer called. It gives slightly different results
  because its priors stay constant at 1/1.1 (`sum(den)` over an axis of length one).
- `error_metrics.py`: Eq. 4 and 5 of the paper. `rerun_gmm_visualizer.py`: viewer, started by default.

Config order is `[roll, pitch, yaw, x, y, z]` (rad, m).

## Docker replication demo

`docker/Dockerfile.demo` is layered on the upstream image and adds `docker/demo/`:

- `run_demo.py`: runs the authors' command, compares with their bundled 2024 result, then repeats the paper's
  random-error test (3 deg, 0.1 m) on the bundled real frames. `--sim` uses a ray-cast three-cube scene instead.
- `evaluation.py`: registration calls, Open3D ICP baselines (settings are ours), errors.
- `simulated_scene.py`: stand-in for the CARLA scene, whose clouds are not public.

There are no tests; `.github/workflows/ci.yml` only checks that both methods run.
