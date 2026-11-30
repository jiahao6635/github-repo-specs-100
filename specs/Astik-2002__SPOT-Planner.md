# Astik-2002/SPOT-Planner — Reimplementation Specification

- **Rank**: 64
- **Repository**: `Astik-2002/SPOT-Planner`
- **URL**: https://github.com/Astik-2002/SPOT-Planner
- **Commit / Snapshot**: `fea716209c5db142137ad3664d286717c7070be6` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

SPOT-Planner implements the SPOT (Spatio-Temporal Obstacle-free Trajectory Planning) framework (project page: https://astik-2002.github.io/ICRA-2026-SPOT/) for autonomous quadrotor UAVs navigating unknown dynamic environments with moving obstacles and noisy depth or point-cloud sensing. The repository integrates a multi-package ROS 2 C++ planning, mapping, and perception stack directly onto a PyBullet-based quadrotor simulation environment derived from `gym-pybullet-drones`.

Core capabilities include:
- **4D Space-Time Corridor Planning**: Dynamic RRT-star safe-region search (`safeRegionRrtStarDynamic`) over `(x, y, z, t)` using a 4D KD-tree and a discretized temporal grid of velocity-propagated dynamic obstacles.
- **Uncertainty-Aware Safe Flight Corridor (SFC) Generation**: Iterative convex polytope inflation via nominal (`CIRI`), spherical-uncertainty (`CIRI_s`), and anisotropic covariance-ellipsoid (`CIRI_e`) decompositions.
- **Trajectory Representation and Failsafe Stitching**: Non-uniform B-spline evaluation and kinematic feasibility checking (`NonUniformBspline`), paired with thread-safe stitching of exploratory trajectories (`ExpTraj`) and safety backup trajectories (`BackupTraj`) inside `CmdTraj`.
- **Dynamic Point-Cloud Filtering and Benchmarking**: A ROS 2 perception filter (`DynamicObstacleFilterNode`), occupancy grid mapping (`rog_map`), an adapted SUPER planner baseline (https://github.com/hku-mars/SUPER), and Python PyBullet benchmark harnesses (`benchmark_toast`, `benchmark_super`, `benchmark_static`, `benchmark_pred_occ_planner`).

Explicit non-goals: hardware flight-controller firmware, physical autopilot drivers, persistent database backends, and HTTP web services are outside scope; execution is strictly local ROS 2 and PyBullet simulation.

## 2. Tech Stack, Runtime, and Dependencies

The codebase totals 5,885,109 source bytes across C++ (5,187,440 bytes, 269 files), Python (628,928 bytes, 81 files), C (50,218 bytes, 2 files), CMake (5 build manifests), and Bash (5 scripts), licensed under MIT (`LICENSE`).

| Layer | Technology or Package | Version or Standard | Declared In |
| :--- | :--- | :--- | :--- |
| Core C++ Planning and Mapping | C++, `ament_cmake`, `rclcpp`, `Eigen3`, `PCL`, `pcl_conversions` | C++17 (`-O3` in `rog_map`), CMake `>= 3.5` and `>= 3.8` | `ros2/src/rrt_path_finder/CMakeLists.txt`, `ros2/src/rog_map/CMakeLists.txt` |
| ROS 2 Interfaces and Transforms | `rosidl_default_generators`, `rosidl_default_runtime`, `std_msgs`, `geometry_msgs`, `sensor_msgs`, `nav_msgs`, `visualization_msgs`, `tf2_ros`, `tf2_eigen`, `tf2_sensor_msgs`, `tf2_geometry_msgs`, `cv_bridge` | C99, C++14 (`mars_quadrotor_msgs`), C++17 (`rrt_path_finder`, `rog_map`) | `ros2/src/custom_interface_gym/CMakeLists.txt`, `ros2/src/mars_quadrotor_msgs/CMakeLists.txt`, `ros2/src/rrt_path_finder/CMakeLists.txt` |
| C++ Utilities | `yaml-cpp`, `fmt` (colored logging), bundled `cereal` | Header-only `cereal`, system `yaml-cpp` | `ros2/src/rog_map/CMakeLists.txt`, `ros2/src/rrt_path_finder/data_structure/cmd_traj.h`, `ros2/src/super_planner/include/cereal/specialize.hpp` |
| Python Runtime and Simulation | `python`, `pybullet`, `gym`, `numpy`, `scipy`, `matplotlib`, `Pillow`, `cycler` | Python `^3.10` (`3.10` Conda, `3.8` CI), `pybullet >= 3.2`, `gym == 0.23.0`, `numpy >= 1.22`, `scipy >= 1.8` | `pyproject.toml`, `environment.yml`, `.github/workflows/push.yml` |
| RL and ROS 2 Python Bridge | `torch`, `ray[rllib]`, `stable-baselines3`, `tensorboard`, `rclpy`, `setuptools`, `pytest` | `torch == 2.5.1`, `ray[rllib] == 2.37.0`, `stable-baselines3 == 2.0.0`, `tensorboard >= 2.9` | `pyproject.toml`, `environment.yml`, `ros2/src/ros2_gym_pybullet_drones/setup.py`, `ros2/src/ros2_gym_pybullet_drones/setup.cfg` |
| Packaging and Media Tools | Poetry (`poetry.core.masonry.api`), Conda (`conda-forge`), `ffmpeg` | `gym-pybullet-drones` v`0.0.3`, `ros2_gym_pybullet_drones` v`0.0.1` | `pyproject.toml`, `environment.yml`, `assignments/README.md`, `files/videos/ffmpeg_png2mp4.sh` |

## 3. Architecture, Directory Layout, and Module Structure

The system follows a four-tier ROS 2 robotics architecture coupled to an in-process PyBullet physics simulator:
1. **Simulation and Control Core**: `gym-pybullet-drones` provides quadrotor dynamics, URDF environment assets, and abstract controller interfaces.
2. **ROS 2 Messaging and Simulation Bridge**: Custom interface packages (`custom_interface_gym`, `mars_quadrotor_msgs`) define wire contracts, while `ros2_gym_pybullet_drones` wraps PyBullet as ROS 2 nodes, sensor publishers, trajectory trackers, and benchmark orchestrators.
3. **Perception and Occupancy Mapping**: `DynamicObstacleFilterNode` segments dynamic obstacles from incoming point clouds and forecasts future obstacle point sets, while `rog_map` builds a local occupancy map library.
4. **Spatio-Temporal Trajectory Planning**: `rrt_path_finder` executes SPOT (4D RRT-star corridor search, CIRI convex decomposition, B-spline optimization, and exploratory-plus-backup trajectory composition), while `super_planner` provides the SUPER baseline for comparative benchmarking.

| Path | Language | Responsibility |
| :--- | :--- | :--- |
| `ros2/src/rrt_path_finder/CMakeLists.txt` | CMake | C++17 ROS 2 build manifest for the core SPOT planner package (`rrt_path_finder`) |
| `ros2/src/rrt_path_finder/src/corridor_finder_dynamic.cpp` | C++17 | `safeRegionRrtStarDynamic`: 4D KD-tree corridor search, temporal dynamic grid, safety radius checking |
| `ros2/src/rrt_path_finder/src/ciri.cpp` | C++17 | `CIRI`: base iterative ellipsoid-and-polytope convex corridor decomposition |
| `ros2/src/rrt_path_finder/src/ciri_ellip.cpp` | C++17 | `CIRI_e`: ellipsoidal covariance uncertainty-aware convex decomposition and tangency check |
| `ros2/src/rrt_path_finder/src/ciri_sphere.cpp` | C++17 | `CIRI_s`: spherical uncertainty-aware convex decomposition and tangency check |
| `ros2/src/rrt_path_finder/src/non_uniform_bspline.cpp` | C++17 | `NonUniformBspline`: knot management, de Boor evaluation, derivatives, kinematic feasibility |
| `ros2/src/rrt_path_finder/src/pcd_manipulation.cpp` | C++17 | `DynamicObstacleFilterNode`: ROS 2 node filtering dynamic point clouds and publishing future predictions |
| `ros2/src/rrt_path_finder/data_structure/exp_traj.h` | C++17 | `ExpTraj`: exploratory position-and-yaw trajectory, SFC polytope vector, goal and backup-prefix flags |
| `ros2/src/rrt_path_finder/data_structure/backup_traj.h` | C++17 | `BackupTraj`: failsafe backup trajectory branching at `start_TT_` with single SFC polytope |
| `ros2/src/rrt_path_finder/data_structure/cmd_traj.h` | C++17 | `CmdTraj`: mutex-guarded composite command trajectory stitching `ExpTraj` and `BackupTraj` |
| `ros2/src/super_planner/CMakeLists.txt` | CMake | Build manifest for the SUPER baseline planner package (`super_planner`) |
| `ros2/src/super_planner/include/cereal/specialize.hpp` | C++ | Embedded `cereal` serialization disambiguation enum and archive specialization macros |
| `ros2/src/rog_map/CMakeLists.txt` | CMake | Builds static library `rog_map` and test node `rog_map_test_node` with `ORIGIN_AT_CORNER` and `USE_ROS2` |
| `ros2/src/custom_interface_gym/CMakeLists.txt` | CMake | Generates `UavControl` service and 9 simulation, trajectory, and dynamic-obstacle ROS 2 messages |
| `ros2/src/mars_quadrotor_msgs/CMakeLists.txt` | CMake | Generates 5 quadrotor state, tracking, and polynomial command ROS 2 messages |
| `ros2/src/ros2_gym_pybullet_drones/setup.py` | Python | ROS 2 Python wrapper package registering 15 simulation, tracker, exporter, and benchmark scripts |
| `ros2/src/ros2_gym_pybullet_drones/setup.cfg` | INI | Install layout and legacy `console_scripts` metadata (retaining waypoint and hover entries) |
| `gym_pybullet_drones/__init__.py`, `gym_pybullet_drones/control/BaseControl.py`, `gym_pybullet_drones/assets/architrave.urdf` | Python, URDF | Base PyBullet quadrotor package, abstract controller class, and obstacle URDF geometry |
| `assignments/aer1216_fall2020_hw1_ctrl.py`, `assignments/aer1216_fall2020_hw1_sim.py`, `assignments/aer1216_fall2020_hw2_ctrl.py`, `assignments/aer1216_fall2020_hw2_sim.py`, `assignments/pybullet_example.py`, `assignments/README.md` | Python, Markdown | Upstream AER1216 quadcopter control exercises and minimal PyBullet usage demo |
| `experiments/learning/multiagent.py`, `experiments/performance/script.py` | Python | Multi-agent RL experiment and simulation throughput benchmark |
| `tests/test_build.py`, `tests/test_examples.py`, `tests/test_experiments.py` | Python | Pytest verification suites for package build, examples, and experiments |
| `build_project.sh`, `files/videos/ffmpeg_png2mp4.sh`, `pyproject.toml`, `environment.yml`, `.github/workflows/push.yml`, `.github/workflows/release.yml` | Bash, TOML, YAML | Workspace build helper, video rendering script, environment specs, and CI release workflows |

## 4. Entry Points and Execution Flow

### Runtime Entry Points
- **Primary SPOT Benchmark CLI**: `ros2 run ros2_gym_pybullet_drones benchmark_toast` (documented in `README.md`, mapped to `ros2_gym_pybullet_drones.benchmark_TOAST:main` in `ros2/src/ros2_gym_pybullet_drones/setup.py`).
- **Comparative Benchmarks**: `benchmark_super`, `benchmark_static`, and `benchmark_pred_occ_planner` in `ros2/src/ros2_gym_pybullet_drones/setup.py`.
- **Perception Node Executable**: `main(int argc, char **argv)` in `ros2/src/rrt_path_finder/src/pcd_manipulation.cpp` initializes `rclcpp`, creates `std::make_shared<DynamicObstacleFilterNode>()` (node name `"dynamic_obstacle_filter_node"`), calls `rclcpp::spin`, and executes `rclcpp::shutdown`.
- **Mapping Test Executable**: `rog_map_test_node` built by `ros2/src/rog_map/CMakeLists.txt` against static library `rog_map`.
- **Simulation Wrapper and Control Scripts**: `aviary_wrapper`, `vision_wrapper`, `vision_client`, `trajectory_tracker`, `trajectory_generator`, `noise_gen`, `model_publisher`, `random_control`, `waypoint_eg`, `pcd_to_csv`, `dep_to_csv` (`setup.py`), plus `waypoint_server`, `waypoint_control`, `hover_control` (`setup.cfg`).
- **Standalone Python and Shell Scripts**: `build_project.sh`, `assignments/aer1216_fall2020_hw1_sim.py`, `assignments/aer1216_fall2020_hw2_sim.py`, `assignments/pybullet_example.py`, `experiments/learning/multiagent.py`, `experiments/performance/script.py`, and `files/videos/ffmpeg_png2mp4.sh`.

### End-to-End Closed-Loop Execution Flow
1. **Simulation Initialization**: A benchmark launcher (e.g., `benchmark_toast`) or `vision_wrapper` instantiates the PyBullet quadrotor world with static geometry (such as `gym_pybullet_drones/assets/architrave.urdf`) and moving obstacles, publishing sensor point clouds (`sensor_msgs::msg::PointCloud2`), dynamic obstacle bounding boxes (`custom_interface_gym::msg::BoundingBoxArray`), and TF2 coordinate frames.
2. **Dynamic Obstacle Filtering and Prediction**: `DynamicObstacleFilterNode` caches obstacle detections in `bboxCallback`, transforms incoming point clouds via `tf_buffer_` inside `rcvPointCloudCallBack`, separates dynamic points from static returns, generates future horizon clouds via `getPredictedPoints`, and publishes indexed predicted clouds (`publishFutureDynamicCloud`, `publishColoredCloud`).
3. **Occupancy Mapping and 4D Corridor Search**: Static returns feed `rog_map` and `safeRegionRrtStarDynamic::setInputStatic`, while moving obstacle `(position, velocity)` states feed `setInputDynamic` and `buildTemporalGrid`. The 4D RRT-star planner expands and refines (`SafeRegionRefine`) a time-indexed collision-free corridor toward the goal.
4. **Convex SFC Construction**: Line segments along the safe path seed `CIRI`, `CIRI_s`, or `CIRI_e::convexDecomposition`, inflating convex `Polytope` regions with optional sensor noise covariance (`computeCovariance`) and outputting tangent obstacle ellipsoids (`tangent_obs`).
5. **Trajectory Generation and Failsafe Stitching**: Position and yaw trajectories are represented via `NonUniformBspline` (validated by `checkFeasibility`) and wrapped into `ExpTraj` and `BackupTraj`. `CmdTraj::setTrajectory` atomically stitches the exploratory prefix with the backup tail under mutex protection.
6. **Tracking and Actuation**: `trajectory_tracker` evaluates commanded states from `CmdTraj` and `DesTrajectory` or `PositionCommand` messages, driving the simulated quadrotor through `BaseControl` derivatives and `UavControl` service calls.

## 5. Core Data Models, Schemas, and State

The system maintains all planning state in memory per ROS 2 node process with no persistent database; optional offline export is handled by CSV dump utilities (`pcd_to_csv`, `dep_to_csv`).

### Core Trajectory Containers (`namespace super_planner`)

```cpp
// Core contracts from exp_traj.h, backup_traj.h, cmd_traj.h
class BackupTraj {
  Trajectory pos_traj_, yaw_traj_;
  double start_WT_, start_TT_;
  bool flag_empty_;
  Vec3f robot_pos_;
  Polytope sfc_;
};

class ExpTraj {
  Trajectory pos_traj_, yaw_traj_;
  double start_WT_, on_backup_start_TT, on_backup_end_TT; // default -1
  bool flag_empty_, goal_connected_, whole_traj_known_free_;
  PolytopeVec sfc_;
};

class CmdTraj {
  std::mutex mtx_;
  Trajectory pos_traj_, yaw_traj_;
  double start_WT_, backup_traj_start_TT_; // sentinel 99999999 when no backup
  double on_backup_start_TT_, on_backup_end_TT_;
  bool flag_empty_, flag_backup_traj_avilibale_, first_part_exp_has_backup_traj_;
};
```

### Geometric, Search, and Spline Models
- **4D Corridor Node (`Node_dynamic`, `NodePtr_dynamic`)** in `ros2/src/rrt_path_finder/src/corridor_finder_dynamic.cpp`: Represents a vertex in 4D space-time `Eigen::Vector4d(x, y, z, t)` with associated safe sphere radius, parent-child ancestry (`isSuccessor`), and tree membership in `NodeList` alongside a 4D KD-tree (`kdTree_`).
- **Convex Corridor Primitives (`Polytope`, `PolytopeVec`, `Ellipsoid`, `Mat3f`, `Vec3f`, `StatePVAJ`, `RET_CODE`)**: Half-space boundaries are represented as `Eigen::MatrixX4d bd` where interior points satisfy `bd * [p, 1]^T <= epsilon_`; tangent planes are `Eigen::Vector4d` homogeneous half-spaces; `Ellipsoid` exposes `toEllipsoidFrame(point)` transforming world points into a unit-sphere coordinate frame centered at `(0, 0, 0)`.
- **B-Spline Model (`NonUniformBspline`)** in `ros2/src/rrt_path_finder/src/non_uniform_bspline.cpp`: Stores control points `Eigen::MatrixXd control_points_` (rows = control points, columns = spatial dimension), spline order `int p_`, knot vector `Eigen::VectorXd u_`, knot interval `double`, and physical velocity and acceleration limits.
- **Serialization Disambiguation (`cereal::specialization`)** in `ros2/src/super_planner/include/cereal/specialize.hpp`: Enum defining `member_serialize`, `member_load_save`, `member_load_save_minimal`, `non_member_serialize`, `non_member_load_save`, and `non_member_load_save_minimal`, paired with `CEREAL_SPECIALIZE_FOR_ALL_ARCHIVES` and `CEREAL_SPECIALIZE_FOR_ARCHIVE`.

### ROS 2 Interface Schemas

| Package | Kind | Interface Names | Base ROS Dependencies |
| :--- | :--- | :--- | :--- |
| `custom_interface_gym` | Service | `UavControl` | `geometry_msgs`, `std_msgs`, `sensor_msgs` |
| `custom_interface_gym` | Messages | `TrajMsg`, `BoundingBoxArray`, `DynamicBbox`, `DesTrajectory`, `ImageArray`, `PcdArray`, `DynamicPoint`, `DynamicPointCloud`, `ServerState` | `geometry_msgs`, `std_msgs`, `sensor_msgs` |
| `mars_quadrotor_msgs` | Messages | `QuadrotorState`, `TrakingPerformance`, `PositionCommand`, `PolynomialTrajectory`, `MpcPositionCommand` | `std_msgs`, `geometry_msgs` |

### State Invariants
- **Wall-Time Epoch Alignment**: Both `ExpTraj::setTrajectory` and `BackupTraj::setTrajectory` copy `start_WT` onto `start_WT_`, `pos_traj_.start_WT`, and `yaw_traj_.start_WT`, then clear `flag_empty_ = false`.
- **Backup Prefix Bounds**: `ExpTraj::getFirstPartBackupTraj` is valid if and only if `on_backup_start_TT >= 0`, `on_backup_end_TT >= 0`, and `on_backup_end_TT >= on_backup_start_TT`.
- **Command Trajectory Atomicity and Sentinel**: `CmdTraj::setTrajectory` acquires `mtx_` (`LOCK_G`). The exploratory-only overload resets `backup_traj_start_TT_ = 99999999` and `flag_backup_traj_avilibale_ = false`, while inheriting any initial backup-prefix window via `checkFirstPartBackupTraj`.
- **KD-Tree Pointer Ownership**: `NodeList` owns `NodePtr_dynamic` shared pointers; `kdTree_` stores non-owning raw `Node_dynamic*` handles returned by `kd_res_item_data`. Lookups must resolve against `NodeList` rather than constructing a new independent `shared_ptr` from the raw pointer.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

The repository exposes ROS 2 DDS topics, services, TF2 listeners, C++ libraries, and ROS 2 CLI console scripts; it does not expose an HTTP server or REST routes.

### ROS 2 Console Script Commands (`ros2 run ros2_gym_pybullet_drones <cmd>`)

| Command | Python Target | Manifest | Purpose |
| :--- | :--- | :--- | :--- |
| `benchmark_toast` | `ros2_gym_pybullet_drones.benchmark_TOAST:main` | `setup.py` | Primary SPOT planner dynamic-environment benchmark |
| `benchmark_super` | `ros2_gym_pybullet_drones.benchmark_super:main` | `setup.py` | SUPER baseline planner benchmark |
| `benchmark_static` | `ros2_gym_pybullet_drones.benchmark_static:main` | `setup.py` | Static-obstacle benchmark scenario |
| `benchmark_pred_occ_planner` | `ros2_gym_pybullet_drones.benchmark_pred_occ_planner:main` | `setup.py` | Predictive occupancy planner benchmark |
| `aviary_wrapper`, `vision_wrapper`, `vision_client` | `aviary_wrapper:main`, `vision_wrapper:main`, `vision_wrapper_client:main` | `setup.py`, `setup.cfg` | PyBullet physics and vision sensor ROS 2 simulation nodes and client |
| `trajectory_tracker`, `trajectory_generator` | `vision_trajectory_tracker:main`, `trajectory_eg:main` | `setup.py` | Vision-loop trajectory tracking and example trajectory publisher |
| `noise_gen`, `model_publisher` | `noise_gen:main`, `model_publisher:main` | `setup.py` | Synthetic sensor noise injection and 3D model visualization publisher |
| `pcd_to_csv`, `dep_to_csv` | `pcd_to_csv:main`, `dep_to_csv:main` | `setup.py` | Point-cloud and depth-map CSV data exporters |
| `random_control`, `waypoint_eg` | `random_control:main`, `waypoint_eg:main` | `setup.py`, `setup.cfg` | Baseline random actuation and waypoint example scripts |
| `waypoint_server`, `waypoint_control`, `hover_control` | `waypoint_control_server:main`, `waypoint_control:main`, `hover_control:main` | `setup.cfg` only | Legacy waypoint control server, waypoint client, and hover controller |

### ROS 2 Node and C++ Library Contracts

| Component | Interface Signatures and Wire Types | Protocol and Semantics |
| :--- | :--- | :--- |
| `DynamicObstacleFilterNode` (`pcd_manipulation.cpp`) | `bboxCallback(BoundingBoxArray::SharedPtr)`, `rcvPointCloudCallBack(PointCloud2::SharedPtr)`, `getPredictedPoints(int step)`, `publishFutureDynamicCloud(cloud, int idx)`, `publishColoredCloud(points, int idx)` | Subscribes to `custom_interface_gym::msg::BoundingBoxArray` and `sensor_msgs::msg::PointCloud2`; queries `tf2_ros::Buffer` and `tf2_ros::TransformListener`; publishes per-horizon future obstacle clouds; `main` exits `0` on `rclcpp::shutdown` |
| `safeRegionRrtStarDynamic` (`corridor_finder_dynamic.cpp`) | `setParam(safety_margin_, search_margin_, deltat, sample_range_, h_fov_, v_fov_, uncertanity_)`, `setStartPt(startPt, endPt)`, `setPt(...)`, `setInputStatic(cloud_in)`, `setInputDynamic(_dynamic_points, origin, start_time)`, `SafeRegionRefine(time_limit)` | In-process C++ API for 4D space-time safe corridor construction, obstacle clearance queries (`radiusSearch`, `queryDynamicObstacles`), and subtree pruning (`clearBranchW`) |
| `CIRI`, `CIRI_s`, `CIRI_e` (`ciri.cpp`, `ciri_sphere.cpp`, `ciri_ellip.cpp`) | `setupParams(robot_r, iter_num)`, `convexDecomposition(...) -> RET_CODE`, `getPolytope(optimized_poly)`, `findEllipsoid(...)`, `findTangentPlaneOfSphere(...)`, `findTangentPlaneOfEllipsoid(...)`, `checkTangency(E, plane)` | In-process C++ SFC generators; `CIRI_s` and `CIRI_e` accept sensor origin `o` and output `std::vector<Ellipsoid>& tangent_obs`; `CIRI_e` adds `computeCovariance` and `bool uncertanity` flag |
| `NonUniformBspline` (`non_uniform_bspline.cpp`) | `setUniformBspline(points, order, interval)`, `setKnot(knot)`, `getTimeSpan(um, um_p)`, `evaluateDeBoor(u)`, `evaluateDeBoorT(t)`, `getDerivative()`, `setPhysicalLimits(vel, acc)`, `checkFeasibility(show)` | In-process C++ spline evaluator and derivative generator enforcing configured velocity and acceleration bounds |
| `CmdTraj`, `ExpTraj`, `BackupTraj` (`cmd_traj.h`, `exp_traj.h`, `backup_traj.h`) | `setTrajectory(...)`, `getPartialTrajectoryByTrajectoryTime(start_t, end_t, pos, yaw)`, `isTTOnBackupTraj(checkTT)`, `backupTrajAvilibale()`, `getPos(t)`, `getVel(t)`, `getYaw(t)`, `getYawRate(t)`, `getYawState(t)`, `lock()`, `unlock()` | Thread-safe command trajectory evaluation and time-slicing interface shared between planner and tracking threads |
| `rog_map` (`ros2/src/rog_map/CMakeLists.txt`) | Static library `rog_map`; executable `rog_map_test_node` | Exports headers and static archive via `ament_export_libraries`; integrates `nav_msgs`, `visualization_msgs`, `tf2_ros`, and `pcl_conversions` |

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 4D Space-Time Corridor Search (`safeRegionRrtStarDynamic`)
1. **Configuration and Spatial Bounds**: `setParam` configures inflation margins (`safety_margin_`, `search_margin_`), temporal discretization `deltat`, sampling radius `sample_range_`, camera frustum (`h_fov_`, `v_fov_`), and sensor uncertainty mode (`uncertanity_`). `setPt` sets start and goal vectors, workspace bounds `[xl, xh] x [yl, yh] x [zl, zh]`, `local_range`, iteration cap `max_iter`, and sampling ratio `sample_portion`.
2. **Obstacle Indexing**: `setInputStatic` loads the static PCL point cloud. `setInputDynamic` ingests moving obstacle `(position, velocity)` pairs relative to sensor origin and `start_time`, then calls `buildTemporalGrid` to project dynamic obstacles across discrete future time slices for fast spatiotemporal lookup in `queryDynamicObstacles(query_pt)`.
3. **4D Nearest-Neighbor and Clearance Checks**: `findNearestVertex4d` converts `Eigen::Vector4d` to `float[4]` and queries `kd_nearest4f(kdTree_, ...)`. `radiusSearch(search_Pt, traj_check)` and `checkRadius` evaluate minimum clearance against static points, dynamic temporal grid cells, and optional depth-dependent noise (`computeNoiseStd`). `getDisMetric` returns a coupled spatial-and-temporal metric `pair<double, double>` between parent and child nodes.
4. **Tree Maintenance and Refinement**: `isSuccessor` prevents cyclic rewiring; `checkingRadius` and `checkNodeUpdate(new_radius, old_radius)` detect obstacle encroachment on existing nodes and prune invalidated branches via `clearBranchW`; `checkValidEnd` tests terminal connection; `SafeRegionRefine(time_limit)` runs anytime rewiring and refinement until elapsed wall time reaches `time_limit`.

### 7.2 Iterative Convex Corridor Decomposition (`CIRI`, `CIRI_s`, `CIRI_e`)
All three CIRI classes inflate a maximum-volume convex polytope around a line-segment seed `(a, b)` inside bounding half-spaces `bd` avoiding obstacle cloud `pc`:

```cpp
// Core decomposition and ellipsoid-tangent projection (ciri.cpp, ciri_ellip.cpp, ciri_sphere.cpp)
RET_CODE convexDecomposition(bd, pc, a, b, o, tangent_obs, uncertanity) {
  Vector4d ah(a.x(), a.y(), a.z(), 1.0), bh(b.x(), b.y(), b.z(), 1.0);
  if ((bd * ah).maxCoeff() > epsilon_ || (bd * bh).maxCoeff() > epsilon_)
    return FAILED_SEED_OUTSIDE_BD;

  // Sensor noise characterization (computeThetaY, computeNoiseStd, computePointCloudNoise)
  // CIRI_e additionally computes anisotropic 3x3 Mat3f via computeCovariance(point)
  // Iterative loop (iter_num times):
  //   1. findEllipsoid(pc, a, b, ell):
  //        f = 0.5 * (a - b).norm(); center = 0.5 * (a + b);
  //        C = f * I; r = [f, f, f]; C(0,0) += robot_r_; r(0) += robot_r_;
  //        if (r(0) > 0) { double ratio = r(1) / r(0); r *= ratio; C *= ratio; }
  //   2. For obstacle points, compute separating tangent half-spaces:
  //        pass_e = obstacle.toEllipsoidFrame(pass_point);
  //        seed_e = obstacle.toEllipsoidFrame(seed_p);
  //        findTangentPlaneOfSphere({0, 0, 0}, 1.0, pass_e, seed_e, plane);
  //        transform plane back to world frame; verify via checkTangency(E, plane).
  //   3. Record tangent_obs (CIRI_s, CIRI_e) and update optimized_poly for getPolytope().
}
```

`CIRI` treats points deterministically with base noise estimation; `CIRI_s` wraps obstacle points with spherical uncertainty bounds and exposes `checkTangency`; `CIRI_e` propagates full `Mat3f` anisotropic sensor covariance via `computeCovariance`, allowing mutable seed adjustment `(a, b)` and runtime toggle of `uncertanity`.

### 7.3 Exploratory-and-Backup Trajectory Stitching and B-Spline Feasibility

```cpp
// Thread-safe stitching and backup-window queries (cmd_traj.h, non_uniform_bspline.cpp)
bool CmdTraj::setTrajectory(const ExpTraj& exp, const BackupTraj& backup) {
  LOCK_G; // mutex guard on mtx_
  Trajectory tmp_pos, tmp_yaw;
  backup_traj_start_TT_ = backup.getStartTT();
  if (!exp.getPartialTrajectoryByTrajectoryTime(0, backup_traj_start_TT_, tmp_pos, tmp_yaw))
    return false; // logs red fmt::print error; leaves previous CmdTraj intact
  pos_traj_ = tmp_pos + backup.posTraj();
  yaw_traj_ = tmp_yaw + backup.yawTraj();
  // propagate start_WT_, mark flag_backup_traj_avilibale_ = true, checkFirstPartBackupTraj(exp)
  return true;
}

bool CmdTraj::isTTOnBackupTraj(const double& checkTT) const {
  if (!backupTrajAvilibale()) return false;
  if (first_part_exp_has_backup_traj_ &&
      checkTT > on_backup_start_TT_ && checkTT < on_backup_end_TT_) return true;
  return checkTT > backup_traj_start_TT_;
}

// NonUniformBspline::checkFeasibility velocity segment check:
// vel = p_ * (P.row(i + 1) - P.row(i)) / (u_(i + p_ + 1) - u_(i + 1));
```

In `NonUniformBspline`, `evaluateDeBoor(u)` performs Cox-de Boor evaluation over knot vector `u_` and span `[um, um_p]` (`getTimeSpan`), while `evaluateDeBoorT(t)` shifts relative time `t` into knot domain. `getDerivativeControlPoints` and `getDerivative` construct the exact order `p_ - 1` derivative B-spline, and `checkFeasibility` checks control-point velocity and acceleration ratios against limits set by `setPhysicalLimits`.

### 7.4 Dynamic Obstacle Point-Cloud Filtering (`DynamicObstacleFilterNode`)
Upon receiving `BoundingBoxArray` updates in `bboxCallback`, the node caches active moving obstacle regions. For each incoming `PointCloud2` in `rcvPointCloudCallBack`, it transforms coordinates using `tf_buffer_`, identifies points falling inside dynamic obstacle bounding boxes, propagates those dynamic points over discrete future time indices via `getPredictedPoints(step)`, and publishes both raw PCL clouds (`publishFutureDynamicCloud`) and color-coded visualization clouds (`publishColoredCloud`) indexed by horizon slot `idx`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters and Build Flags

| Parameter or Macro | Scope | Default or Value | Source |
| :--- | :--- | :--- | :--- |
| `ROOT_DIR`, `ORIGIN_AT_CORNER`, `USE_ROS2` | `rog_map` compile definitions | Corner-origin ROS 2 mode, `-O3 -Wall -g -fPIC` | `ros2/src/rog_map/CMakeLists.txt` |
| `-Werror=unused-variable`, `-Werror=return-type`, `-DQT_NO_VERSION_TAGGING` | `rog_map` compiler flags | Strict return and unused-variable checks | `ros2/src/rog_map/CMakeLists.txt` |
| `CMP0057 NEW`, `CMP0054 NEW`, `CMP0074 NEW` | CMake policies | Policy compliance and `PCL_ROOT` suppression | `ros2/src/rog_map/CMakeLists.txt`, `ros2/src/rrt_path_finder/CMakeLists.txt` |
| `robot_r`, `iter_num` | `CIRI`, `CIRI_s`, `CIRI_e` | Configured via `setupParams(robot_r, iter_num)` | `ros2/src/rrt_path_finder/src/ciri.cpp` |
| `safety_margin_`, `search_margin_`, `deltat`, `sample_range_`, `h_fov_`, `v_fov_`, `uncertanity_` | `safeRegionRrtStarDynamic` | Configured via `setParam(...)` | `ros2/src/rrt_path_finder/src/corridor_finder_dynamic.cpp` |
| `vel`, `acc` | `NonUniformBspline` | Configured via `setPhysicalLimits(vel, acc)` | `ros2/src/rrt_path_finder/src/non_uniform_bspline.cpp` |
| `TEST_PYPI_API_TOKEN` | GitHub Actions secret | Used to publish wheel to Test PyPI | `.github/workflows/release.yml` |

### Error Handling and Boundary Conditions
- **Out-of-Bounds Corridor Seeds**: `CIRI`, `CIRI_s`, and `CIRI_e::convexDecomposition` test homogeneous endpoints `ah` and `bh` against `bd` with tolerance `epsilon_` and immediately return an error `RET_CODE` if either endpoint lies outside the bounding polytope.
- **Degenerate Ellipsoid Length**: `findEllipsoid` guards rescaling with `if (r(0) > 0)` to prevent division by zero when `a == b` and `robot_r_ == 0`.
- **Partial Trajectory Slicing Failures**: `ExpTraj`, `BackupTraj`, and `CmdTraj::getPartialTrajectoryByTrajectoryTime` return `false` if either `pos_traj_` or `yaw_traj_` slicing fails. `CmdTraj::setTrajectory(exp, backup)` treats a slicing failure as atomic abort, printing a red `fmt::print` diagnostic without mutating active command trajectories.
- **Invalid Backup Prefix Interval**: `ExpTraj::getFirstPartBackupTraj` returns `false` whenever `on_backup_start_TT < 0`, `on_backup_end_TT < 0`, or `on_backup_end_TT < on_backup_start_TT`.
- **Thread Concurrency**: All `CmdTraj` mutations lock `mtx_` via `LOCK_G`; callers performing multi-step reads use explicit `lock()` and `unlock()`.

### Known Compatibility Quirks and Deployment
- **Manifest Entry-Point Drift**: `ros2/src/ros2_gym_pybullet_drones/setup.py` registers 15 scripts (including `benchmark_toast`, `benchmark_super`, `trajectory_tracker`, and CSV exporters), whereas `ros2/src/ros2_gym_pybullet_drones/setup.cfg` registers 8 entries including legacy `waypoint_server`, `waypoint_control`, and `hover_control`. Reimplementations should reconcile both sets into a single manifest.
- **Python Version Skew**: `pyproject.toml` and `environment.yml` target Python `3.10`, while `.github/workflows/push.yml` and `.github/workflows/release.yml` execute tests and Poetry builds under Python `3.8`.
- **Exact Wire and API Spellings**: Preserve exact identifiers `backupTrajAvilibale`, `uncertanity`, `outter_plane`, and `TrakingPerformance` when maintaining drop-in binary or ROS 2 message compatibility.
- **CI and Release Deployment**: Pushing triggers `.github/workflows/push.yml` on `ubuntu-latest` (editable install plus `pytest`). Publishing a GitHub release runs `.github/workflows/release.yml`, re-running tests, building distributions via `poetry build`, and uploading artifacts to `https://test.pypi.org/legacy/`.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
# 1. Provision Conda environment and install Python simulation package
conda env create -f environment.yml
conda activate drones
pip3 install --upgrade pip
pip3 install -e .

# 2. Build ROS 2 workspace packages (interfaces, rog_map, rrt_path_finder, super_planner, bridge)
bash build_project.sh

# 3. Launch primary SPOT planner benchmark in PyBullet
ros2 run ros2_gym_pybullet_drones benchmark_toast

# 4. Run Python unit test suites
python -m pytest tests/test_build.py tests/test_examples.py tests/test_experiments.py
```

For media post-processing of simulation frames, invoke `files/videos/ffmpeg_png2mp4.sh` with `ffmpeg` installed.

### Ordered Reimplementation Steps
1. **ROS 2 Interface Layer**: Recreate `custom_interface_gym` (`UavControl` service plus 9 messages) and `mars_quadrotor_msgs` (5 quadrotor messages) matching `ros2/src/custom_interface_gym/CMakeLists.txt` and `ros2/src/mars_quadrotor_msgs/CMakeLists.txt`.
2. **PyBullet Simulation and ROS 2 Bridge**: Implement `gym_pybullet_drones` (`BaseControl`, URDF asset loader for `gym_pybullet_drones/assets/architrave.urdf`, physics stepping) and the `ros2_gym_pybullet_drones` console nodes (`aviary_wrapper`, `vision_wrapper`, `trajectory_tracker`, and benchmark scripts).
3. **Mapping and Dynamic Perception**: Build the `rog_map` static C++17 library (`ORIGIN_AT_CORNER`, `USE_ROS2`) and `DynamicObstacleFilterNode` (`ros2/src/rrt_path_finder/src/pcd_manipulation.cpp`) with TF2 buffering, bounding-box point segmentation, and multi-step prediction publishers.
4. **4D Space-Time Corridor Finder**: Implement `safeRegionRrtStarDynamic` (`ros2/src/rrt_path_finder/src/corridor_finder_dynamic.cpp`) with 4D KD-tree indexing, temporal dynamic obstacle grids, safe radius validation, and `SafeRegionRefine`.
5. **Convex SFC Generators**: Implement `CIRI`, `CIRI_s`, and `CIRI_e` with boundary checks, iterative `findEllipsoid`, ellipsoid-to-sphere tangent plane projection, sensor noise std and `Mat3f` covariance modeling, and `checkTangency`.
6. **B-Spline and Trajectory Management**: Implement `NonUniformBspline` (`evaluateDeBoor`, `evaluateDeBoorT`, `getDerivative`, `checkFeasibility`) and the `ExpTraj`, `BackupTraj`, and mutex-protected `CmdTraj` stitching pipeline.
7. **Baseline Integration and Verification**: Integrate `super_planner` (with `cereal` archive specialization support), run `tests/test_build.py`, `tests/test_examples.py`, and `tests/test_experiments.py`, and validate dynamic collision avoidance via `benchmark_toast` and `benchmark_super`.

### Grounded Source Provenance
- **Inspectable Paths Referenced**: `README.md`, `LICENSE`, `CITATION.cff`, `pypi_description.md`, `.gitignore`, `ros2/.gitignore`, `pyproject.toml`, `environment.yml`, `build_project.sh`, `.github/workflows/push.yml`, `.github/workflows/release.yml`, `files/logs/foo.txt`, `files/videos/ffmpeg_png2mp4.sh`, `gym_pybullet_drones/__init__.py`, `gym_pybullet_drones/control/BaseControl.py`, `gym_pybullet_drones/assets/architrave.urdf`, `assignments/README.md`, `assignments/aer1216_fall2020_hw1_ctrl.py`, `assignments/aer1216_fall2020_hw1_sim.py`, `assignments/aer1216_fall2020_hw2_ctrl.py`, `assignments/aer1216_fall2020_hw2_sim.py`, `assignments/pybullet_example.py`, `experiments/learning/multiagent.py`, `experiments/performance/script.py`, `tests/test_build.py`, `tests/test_examples.py`, `tests/test_experiments.py`, `ros2/src/custom_interface_gym/CMakeLists.txt`, `ros2/src/mars_quadrotor_msgs/CMakeLists.txt`, `ros2/src/rog_map/CMakeLists.txt`, `ros2/src/ros2_gym_pybullet_drones/setup.cfg`, `ros2/src/ros2_gym_pybullet_drones/setup.py`, `ros2/src/rrt_path_finder/CMakeLists.txt`, `ros2/src/super_planner/CMakeLists.txt`, `ros2/src/super_planner/include/cereal/specialize.hpp`, `ros2/src/rrt_path_finder/data_structure/backup_traj.h`, `ros2/src/rrt_path_finder/data_structure/cmd_traj.h`, `ros2/src/rrt_path_finder/data_structure/exp_traj.h`, `ros2/src/rrt_path_finder/src/ciri.cpp`, `ros2/src/rrt_path_finder/src/ciri_ellip.cpp`, `ros2/src/rrt_path_finder/src/ciri_sphere.cpp`, `ros2/src/rrt_path_finder/src/corridor_finder_dynamic.cpp`, `ros2/src/rrt_path_finder/src/non_uniform_bspline.cpp`, `ros2/src/rrt_path_finder/src/pcd_manipulation.cpp`.
- **Inspectable Symbols Referenced**: `super_planner.BackupTraj` (`setEmpty`, `empty`, `setRobotPos`, `getRobotPos`, `getStartTT`, `setTrajectory`, `getTotalDuration`, `getPos`, `getVel`, `getYawState`, `setSFC`, `getSFC`, `posTraj`, `yawTraj`, `getStartWallTime`, `getPartialTrajectoryByTrajectoryTime`), `super_planner.ExpTraj` (`connectedToGoal`, `getSFCSize`, `getFirstPartBackupTraj`, `setGoalConnectedFlag`, `setWholeTrajKnownFreeFlag`, `wholeTrajKnownFree`), `super_planner.CmdTraj` (`checkFirstPartBackupTraj`, `lock`, `unlock`, `isTTOnBackupTraj`, `backupTrajAvilibale`, `getBackupTrajStartTT`, `getYaw`, `getYawRate`), `super_planner.CIRI`, `super_planner.CIRI_e`, `super_planner.CIRI_s` (`computeThetaY`, `computeNoiseStd`, `computePointCloudNoise`, `computeCovariance`, `convexDecomposition`, `getPolytope`, `setupParams`, `findTangentPlaneOfSphere`, `findEllipsoid`, `findTangentPlaneOfEllipsoid`, `checkTangency`), `safeRegionRrtStarDynamic` (`setParam`, `reset`, `setStartPt`, `setPt`, `getDis`, `getDis4d`, `isSuccessor`, `checkValidEnd`, `checkRadius`, `checkNodeUpdate`, `setInputStatic`, `setInputDynamic`, `buildTemporalGrid`, `queryDynamicObstacles`, `getDisMetric`, `radiusSearch`, `checkingRadius`, `clearBranchW`), `NonUniformBspline` (`setUniformBspline`, `setKnot`, `getKnot`, `getTimeSpan`, `getControlPoint`, `getHeadTailPts`, `evaluateDeBoor`, `evaluateDeBoorT`, `getDerivativeControlPoints`, `getDerivative`, `getInterval`, `setPhysicalLimits`), and `DynamicObstacleFilterNode` (`bboxCallback`, `rcvPointCloudCallBack`, `getPredictedPoints`, `publishFutureDynamicCloud`, `publishColoredCloud`, `main`).