# CLAUDE.md

## What this is

Code released with "JORD: A Benchmark Dataset for Off-Road LiDAR Place Recognition and SLAM"
(ICRA 2025). JORD is an off-road dataset recorded with a Velodyne VLP-16, an EG320N IMU and a
NovAtel GNSS. The repository holds two things:

- `Place_Recognition_Frame/`: a catkin package (`JM_LCD`) with one executable, `jm_lcd`, that
  runs a handcrafted LiDAR place-recognition descriptor over a KITTI (`.bin`) or JORD (`.pcd`)
  sequence and writes one line per frame: `frame_index best_match distance`. Descriptors live
  in `include/` (SC, ISC, SC_I, M2DP, Iris, CSSC, NDD, ESF, BoW3D/LinK3D, NDTMC). Python scripts
  in `scripts/` compute precision/recall and max F1 (`PRLine.py`) against a loop ground truth
  made by `scripts/JORD_getLoopGT.cpp` (all frames within 4 m; frames within 50 indices are
  excluded in `PRLine.read_gt`).
- `LiDAR_SLAM/`: zip archives of third-party SLAM systems used as baselines (LeGO-LOAM,
  LIO-SAM, FAST_LIO, loam_velodyne, Light-LOAM) and `pkg2.1.zip`, a player for the JORD
  recording format.

The dataset itself is only on Baidu Netdisk (README link), which needs a logged-in account.

## Build

ROS Noetic, PCL, OpenCV 4, Eigen, Boost (program_options). Put `Place_Recognition_Frame` in a
catkin workspace as `src/JM_LCD` and run `catkin_make -j3`. Its CMakeLists globs every `*.cpp`
below the package except `test/` and `scripts/`, so only `src/jm_lcd.cpp` has a `main`.

## Run

```
jm_lcd -d JORD -s 01 -n SC     # -d KITTI|JORD, -s sequence, -n SC|ISC|M2DP|Iris|CSSC|NDD|ESF|BoW3D|NDTMC
python3 scripts/PRLine.py <loop_gt.txt> <result.txt> ...
```

Paths are hard-coded in `src/lcd_manager.cpp`: input `/mnt/1t/dataset/JORD/jord_pcd/<seq>/`
(or `/mnt/1t/dataset/KITTI/kitti_bin/<seq>/`), output
`/home/jlurobot/catkin_ws/src/JM_LCD/results/<DESC>_JORD_<seq>.txt`; NDTMC also writes debug
files to `/home/liaolizhou/Myproject_copy/data/`. BoW3D writes the number of matched keypoints
(larger is better), not a distance.

## Docker

`Dockerfile` (root, `ros:noetic-perception-focal`) builds only the place-recognition package
and maps the hard-coded folders onto `/data` (input, read-only) and `/results`.

- `docker/fetch_boreas_subset.py <out>`: since JORD cannot be downloaded without a Baidu
  account, builds a substitute sequence in JORD layout from the public Boreas dataset
  (`boreas-2020-11-26-13-58`, 725 keyframes 3 m apart, 16 of 128 rings kept, 4 m loop GT).
- `docker/run_demo.sh` (default CMD): runs each descriptor on `/data/jord_pcd/$SEQ`, scores it
  with `docker/evaluate_pr.py` (imports the authors' `PRLine.py`), prints
  `[demo] RESULT: PASS|FAIL`.

See the Dockerfile header for the exact commands. The SLAM zips are not built.
