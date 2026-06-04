# nav_adapter_pkg

ROS1 `move_base` 导航适配包。核心节点是 `scripts/nav_adapter.py`，它把
`move_base` action 接口封装成上层更容易使用的 topic 接口，并额外提供视觉目标导航模式。

本文档按当前代码和 `launch/nav_adapter.launch` 整理，默认工作空间为
`/home/nvidia/catkin_ws`。

## 功能概览

`nav_adapter` 有两条使用路径：

- 普通导航：上层发布 `/nav_goal_simple` 或 `/nav_goal_point`，节点转换为
  `move_base` goal，并发布状态、距离、ETA、到达标志和健康状态。
- 视觉目标导航：视觉模块发布 `/vision_target_point`，节点把目标点转到 `map`
  坐标系，围绕视觉目标自动选择可规划的停靠点，驱动 `move_base` 靠近目标，并用视觉距离和里程计速度确认最终到达。

当前实现包含：

- `Float64MultiArray [x, y, yaw_deg]` 简单目标输入。
- `PointStamped` 目标输入，支持 TF 转 `map`，并按策略生成 yaw。
- `stop` / `cancel` / `pause` / `resume` / `clear_costmaps` 控制接口。
- 状态机、事件流、失败原因、健康状态和 ready 标志。
- 全局路径长度、目标直线距离、near-goal、ETA 监控。
- 视觉目标有效性、视觉距离、视觉到达、视觉速度限制输出。
- 视觉候选点搜索：直线修正点、几何扇形候选、costmap 空闲格搜索、`make_plan` 可规划性验证。
- 视觉恢复：NO_PLAN、move_base 失败、进展不足、候选点失败后的 costmap 清理、候选点重试和中间点重试。
- 可选文件日志。

## 文件结构

```text
nav_adapter_pkg/
├── CMakeLists.txt
├── package.xml
├── launch/
│   └── nav_adapter.launch
├── scripts/
│   └── nav_adapter.py
└── README.md
```

## 运行前提

启动 `nav_adapter` 前，需要先保证以下运行面存在：

- `roscore` 已启动。
- `map -> base_link` TF 可用。
- `move_base` action server 可连接，默认名为 `/move_base`。
- 全局规划话题可订阅，当前 launch 默认是 `/move_base_node/GlobalPlanner/plan`。
- 清 costmap 服务可调用，当前 launch 默认是 `/move_base_node/clear_costmaps`。
- 如果使用视觉目标导航，还需要：
  - `/vision_target_point` 发布 `geometry_msgs/PointStamped`。
  - 视觉点的 `header.frame_id` 能通过 TF 转到 `map`。
  - `/odom_fusion` 发布 `nav_msgs/Odometry`，用于判断最终停车速度。
  - `/move_base_node/global_costmap/costmap` 发布 `nav_msgs/OccupancyGrid`，用于候选点避障筛选。
  - `/move_base_node/GlobalPlanner/make_plan` 提供 `nav_msgs/GetPlan` 服务，用于候选点可规划性验证。

`nav_adapter.launch` 默认会补一条静态 TF：

```text
fixed_camera -> camera_color_optical_frame
```

如果相机驱动或外部标定已经发布了更准确的 optical frame TF，启动时关闭它：

```bash
roslaunch nav_adapter_pkg nav_adapter.launch enable_fixed_camera_optical_bridge_tf:=false
```

## 编译和启动

```bash
cd /home/nvidia/catkin_ws
catkin_make --pkg nav_adapter_pkg
source devel/setup.bash
```

普通启动：

```bash
roslaunch nav_adapter_pkg nav_adapter.launch
```

禁用视觉目标模式，只保留普通导航接口：

```bash
roslaunch nav_adapter_pkg nav_adapter.launch enable_visual_target_mode:=false
```

指定视觉目标输入话题：

```bash
roslaunch nav_adapter_pkg nav_adapter.launch vision_target_topic:=/vision_target_point
```

批量视觉规划测试模式：

```bash
roslaunch nav_adapter_pkg nav_adapter.launch visual_batch_test_mode:=true
```

节点启动时会等待 `move_base` action server。看到类似以下日志后才表示 action 已连接：

```text
Connected to move_base.
```

## Topic 接口

### 输入

| 话题 | 类型 | 说明 |
| --- | --- | --- |
| `/nav_goal_simple` | `std_msgs/Float64MultiArray` | 普通导航目标，格式为 `[x, y, yaw_deg]`，坐标系为 `map`，yaw 单位为度。 |
| `/nav_goal_point` | `geometry_msgs/PointStamped` | 普通点目标，可带任意可转到 `map` 的 frame；yaw 由 `point_yaw_mode` 生成。 |
| `/vision_target_point` | `geometry_msgs/PointStamped` | 视觉目标点输入；仅 `enable_visual_target_mode=true` 时订阅，默认会自动触发视觉导航。 |
| `/nav_cancel` | `std_msgs/Empty` | 取消当前 goal，发布零速度脉冲，状态变为 `CANCELED`。 |
| `/nav_stop` | `std_msgs/Empty` | 急停当前 goal，发布零速度脉冲，状态变为 `STOPPED`。 |
| `/nav_pause` | `std_msgs/Empty` | 保存当前 goal，取消 move_base，并发布零速度。 |
| `/nav_resume` | `std_msgs/Empty` | 重新发送 pause 前保存的 goal。 |
| `/nav_clear_costmaps` | `std_msgs/Empty` | 调用 clear costmaps 服务。 |

普通导航 goal 会退出当前视觉导航模式，并抑制旧视觉目标的自动重启，直到收到新的视觉目标。

### 输出

| 话题 | 类型 | 说明 |
| --- | --- | --- |
| `/nav_goal_status` | `std_msgs/String` | 可读状态文本。 |
| `/nav_state` | `std_msgs/String` | 状态机枚举值。 |
| `/nav_is_active` | `std_msgs/Bool` | 当前是否有活跃导航 goal。 |
| `/nav_arrived` | `std_msgs/Bool` | 普通导航到达标志；视觉成功时也会置为 `true`。 |
| `/nav_current_goal` | `geometry_msgs/PoseStamped` | 当前发给 move_base 的 goal，latched。 |
| `/nav_goal_distance` | `std_msgs/Float32` | 机器人到当前 move_base goal 的直线距离，单位米；无 goal 时为 `-1.0`。 |
| `/nav_near_goal` | `std_msgs/Bool` | 是否进入 `near_goal_distance`。 |
| `/nav_path_length` | `std_msgs/Float32` | 当前全局规划路径长度，单位米。 |
| `/nav_eta` | `std_msgs/Float32` | ETA 估计，`path_length / expected_speed`；不可估计时为 `-1.0`。 |
| `/nav_ready` | `std_msgs/Bool` | 健康状态为 `OK` 时为 `true`。 |
| `/nav_health` | `std_msgs/String` | `OK` / `NO_MOVE_BASE` / `NO_TF` / `NO_PLAN`。 |
| `/nav_failure_reason` | `std_msgs/String` | 最近一次失败原因。 |
| `/nav_event` | `std_msgs/String` | 事件流，适合联调和排障。 |
| `/nav_visual_target` | `geometry_msgs/PointStamped` | 最新视觉目标的 `map` 坐标，latched。 |
| `/nav_visual_distance` | `std_msgs/Float32` | 机器人到视觉目标的直线距离，单位米；无目标时为 `-1.0`。 |
| `/nav_visual_target_valid` | `std_msgs/Bool` | 最新视觉目标是否仍在 `vision_timeout` 有效期内。 |
| `/nav_visual_arrived` | `std_msgs/Bool` | 视觉目标导航是否完成。 |
| `/nav_speed_limit` | `std_msgs/Float32` | 视觉导航建议速度上限；本节点只发布，不直接改写 move_base 速度。 |

### 其他订阅和服务

| 接口 | 类型 | 默认值 | 用途 |
| --- | --- | --- | --- |
| `cmd_vel_topic` | `geometry_msgs/TwistStamped` | `/motion_target/target_speed_chassis` | stop/cancel/pause/视觉成功时发布零速度脉冲。 |
| `odom_topic` | `nav_msgs/Odometry` | `/odom_fusion` | 计算当前线速度和角速度，用于视觉成功确认。 |
| `global_plan_topic` | `nav_msgs/Path` | `/move_base_node/GlobalPlanner/plan` | 计算路径长度、ETA 和 NO_PLAN。 |
| `map_topic` | `nav_msgs/OccupancyGrid` | `/move_base_node/global_costmap/costmap` | 视觉候选点空闲/障碍判断。 |
| `clear_costmaps_service` | `std_srvs/Empty` | `/move_base_node/clear_costmaps` | 手动或视觉恢复时清 costmap。 |
| `make_plan_service` | `nav_msgs/GetPlan` | `/move_base_node/GlobalPlanner/make_plan` | 视觉候选点可规划性验证。 |

注意：零速度消息类型固定为 `TwistStamped`。如果底盘只接受 `geometry_msgs/Twist`，需要在外部做桥接或修改 `cmd_vel_topic` 对应链路。

## 普通导航使用

发送 `[x, y, yaw_deg]`：

```bash
rostopic pub -1 /nav_goal_simple std_msgs/Float64MultiArray "data: [2.0, 1.5, 90.0]"
```

发送 `PointStamped`：

```bash
rostopic pub -1 /nav_goal_point geometry_msgs/PointStamped \
  "header:
    frame_id: 'map'
  point:
    x: 2.0
    y: 1.5
    z: 0.0"
```

控制：

```bash
rostopic pub -1 /nav_stop std_msgs/Empty
rostopic pub -1 /nav_cancel std_msgs/Empty
rostopic pub -1 /nav_pause std_msgs/Empty
rostopic pub -1 /nav_resume std_msgs/Empty
rostopic pub -1 /nav_clear_costmaps std_msgs/Empty
```

观察：

```bash
rostopic echo /nav_state
rostopic echo /nav_event
rostopic echo /nav_arrived
rostopic echo /nav_failure_reason
rostopic echo /nav_goal_distance
rostopic echo /nav_health
rostopic echo /nav_ready
```

普通导航行为要点：

- 新普通 goal 会取消旧 goal，然后发送新 goal。
- `PointStamped` 会先转到 `map`，再根据 `point_yaw_mode` 生成 yaw。
- 目标距离小于 `min_goal_distance` 时，普通导航直接视为到达，不发送给 move_base。
- `pause` 不是 move_base 原生暂停，而是保存当前 goal、cancel move_base、发零速度；`resume` 会重新发送保存的 goal。

## 视觉目标导航使用

启动视觉模式：

```bash
roslaunch nav_adapter_pkg nav_adapter.launch enable_visual_target_mode:=true
```

发布视觉目标。真实系统通常由视觉节点发布；手动测试可用：

```bash
rostopic pub -1 /vision_target_point geometry_msgs/PointStamped \
  "header:
    frame_id: 'map'
  point:
    x: 2.0
    y: 1.5
    z: 0.0"
```

如果视觉点来自相机坐标系，例如 `camera_color_optical_frame`，必须保证
`map -> ... -> camera_color_optical_frame` TF 链完整：

```bash
rosrun tf tf_echo map camera_color_optical_frame
```

视觉导航观察项：

```bash
rostopic echo /nav_event
rostopic echo /nav_visual_target
rostopic echo /nav_visual_target_valid
rostopic echo /nav_visual_distance
rostopic echo /nav_visual_arrived
rostopic echo /nav_speed_limit
rostopic echo /nav_state
rostopic echo /nav_failure_reason
```

视觉模式流程：

1. 收到 `/vision_target_point` 后，检查 frame、数值和时间戳。
2. 将目标点转到 `map`，发布到 `/nav_visual_target`。
3. 若当前导航空闲且允许自动启动，进入 `VISUAL/FIRST_STAGE`。
4. 围绕视觉目标生成候选停靠点，优先选直线修正候选，其次几何扇形候选和 costmap 空闲格搜索候选。
5. 对候选点调用 `make_plan`，只选择可规划候选点发给 `move_base`。
6. 接近目标或路径变短时，进入 `FINAL_STAGE`，重新选择更合适的最终停靠点。
7. 当视觉距离小于 `success_distance_to_visual_target`，且 odom 线速度、角速度都低于成功阈值并保持 `success_hold_time` 后，取消 move_base、发布零速度并确认停车。
8. 停车确认通过后发布 `/nav_visual_arrived=true` 和 `/nav_arrived=true`，状态变为 `SUCCEEDED`。

视觉模式下，`move_base` 自己返回 `SUCCEEDED` 不等于视觉任务完成。节点还会等待视觉距离和底盘速度满足最终成功条件。

## 状态和事件

`/nav_state` 可能值：

```text
IDLE
SENDING
ACTIVE
SUCCEEDED
FAILED
CANCELED
STOPPED
PAUSED
TIMEOUT
NO_PLAN
TF_ERROR
REJECTED
```

普通导航典型状态：

```text
IDLE -> SENDING -> ACTIVE -> SUCCEEDED
```

异常或控制分支：

```text
ACTIVE -> CANCELED / STOPPED / PAUSED / TIMEOUT / NO_PLAN / FAILED / REJECTED
```

视觉导航内部还有 `visual_stage`，不会直接发布成单独 topic，但会写入日志和调试快照：

```text
NONE
FIRST_STAGE
FINAL_STAGE
RECOVERY
STOPPING_CONFIRM
```

常见 `/nav_event`：

| 事件 | 含义 |
| --- | --- |
| `GOAL_SENT` | 已向 move_base 发送 goal。 |
| `ACTIVE` | move_base 已接受 goal。 |
| `NEAR_GOAL` | 到当前 move_base goal 的距离进入 near-goal 阈值。 |
| `NO_PLAN` | 全局规划为空或长时间无更新。 |
| `VISUAL_TARGET_RECEIVED` | 收到并转换视觉目标。 |
| `VISUAL_NAV_STARTED` | 视觉导航启动。 |
| `VISUAL_FIRST_STAGE_*_SELECTED` | 选中了 first-stage 候选点。 |
| `VISION_FIRST_STAGE_GOAL_SENT` | first-stage goal 已发送。 |
| `VISION_REJUDGE_TRIGGERED_BY_PATH` | 因路径变短触发 final-stage 重判。 |
| `VISION_REJUDGE_TRIGGERED_BY_DISTANCE` | 因视觉距离变近触发 final-stage 重判。 |
| `VISION_FINAL_STOP_GOAL_SENT` | final-stage 停靠 goal 已发送。 |
| `VISUAL_NAV_RECOVERY_CLEAR_COSTMAP` | 视觉恢复时清理 costmap。 |
| `VISUAL_NAV_RECOVERY_RETRY` | 视觉恢复重试。 |
| `VISUAL_TARGET_REACHED` | 视觉任务确认成功。 |
| `VISUAL_NAV_FAILED` | 视觉任务失败结束。 |

## 关键参数

所有参数都是节点私有参数，默认值以 `launch/nav_adapter.launch` 为准。

### launch 参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `enable_fixed_camera_optical_bridge_tf` | `true` | 是否发布 `fixed_camera -> camera_color_optical_frame` 静态 TF。 |
| `enable_visual_target_mode` | `true` | 是否订阅视觉目标并启用视觉导航。 |
| `visual_batch_test_mode` | `false` | 批量视觉测试模式，放宽部分 first-stage NO_PLAN 判定并处理 cancel 竞态。 |
| `vision_target_topic` | `/vision_target_point` | 视觉目标输入话题。 |

### 基础导航

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `map_frame` | `map` | 地图坐标系。 |
| `base_frame` | `base_link` | 底盘坐标系。 |
| `move_base` | `/move_base` | move_base action server。 |
| `point_yaw_mode` | `face_target` | `PointStamped` yaw 策略：`face_target` / `keep_current` / `fixed`。 |
| `fixed_yaw_deg` | `0.0` | `point_yaw_mode=fixed` 时使用。 |
| `min_goal_distance` | `0.20` | 低于该距离的普通目标直接视为到达。 |
| `near_goal_distance` | `0.50` | 发布 `/nav_near_goal=true` 的距离阈值。 |
| `expected_speed` | `0.35` | ETA 估计速度，单位 m/s。 |
| `goal_timeout_sec` | `0.0` | 单个 goal 超时，`0.0` 表示关闭。 |
| `monitor_rate` | `5.0` | 监控定时器频率，单位 Hz。 |

### NO_PLAN 检测

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `no_plan_timeout_sec` | `5.0` | active 状态下超过该时间无全局规划更新，判定 `NO_PLAN`。 |
| `empty_plan_limit` | `3` | 连续收到空路径达到该次数，判定 `NO_PLAN`。 |
| `goal_plan_endpoint_tolerance` | `0.25` | 全局规划终点与当前 goal 的允许误差，超出会忽略 stale plan。 |
| `visual_first_stage_empty_plan_limit` | `5` | 视觉 first-stage 起步阶段的空 plan 次数阈值。 |
| `visual_first_stage_no_plan_timeout_sec` | `6.0` | 视觉 first-stage 起步阶段的无 plan 超时。 |
| `visual_first_stage_empty_plan_grace_sec` | `0.8` | 视觉 first-stage 起步阶段空 plan 宽限时间。 |
| `visual_batch_empty_plan_limit` | `8` | 批测模式 first-stage 空 plan 次数阈值。 |
| `visual_batch_no_plan_timeout_sec` | `8.0` | 批测模式 first-stage 无 plan 超时。 |
| `visual_batch_empty_plan_grace_sec` | `1.0` | 批测模式 first-stage 空 plan 宽限时间。 |

### 视觉目标有效性和成功条件

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `vision_timeout` | `1.5` | 视觉目标超过该时间未更新，则 `/nav_visual_target_valid=false`。 |
| `vision_hard_timeout` | `5.0` | 视觉目标超过该时间会被认为硬超时。 |
| `visual_target_active_persist_sec` | `30.0` | 视觉导航中允许旧目标继续用于恢复的最长时间下限。 |
| `stand_off_distance` | `1.0` | 期望停在视觉目标前的距离。 |
| `success_distance_to_visual_target` | `1.0` | 视觉成功的最大目标距离。 |
| `success_linear_vel` | `0.05` | 视觉成功要求的最大线速度。 |
| `success_angular_vel` | `0.10` | 视觉成功要求的最大角速度。 |
| `success_hold_time` | `1.0` | 成功条件保持时间。 |
| `post_cancel_confirm_time` | `0.5` | 成功后取消 move_base，再检查停车的间隔。 |
| `post_cancel_max_linear_vel` | `0.03` | 停车确认最大线速度。 |
| `post_cancel_max_angular_vel` | `0.05` | 停车确认最大角速度。 |

### 视觉候选点和规划验证

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `make_plan_service` | `/move_base_node/GlobalPlanner/make_plan` | 候选点可规划性检查服务。 |
| `make_plan_tolerance` | `0.05` | 调用 `make_plan` 的容差。 |
| `make_plan_min_plan_poses` | `2` | plan pose 数少于该值视为不可规划。 |
| `map_topic` | `/move_base_node/global_costmap/costmap` | 候选点空闲判断用 costmap。 |
| `visual_candidate_radius_step` | `0.25` | 候选停靠半径步长。 |
| `visual_candidate_radius_levels` | `3` | 停靠半径内外扩展层数。 |
| `visual_candidate_angle_range_deg` | `90.0` | first-stage 几何候选角度范围。 |
| `visual_candidate_angle_step_deg` | `15.0` | first-stage 几何候选角度步长。 |
| `stop_candidate_angle_range_deg` | `45.0` | final-stage 停靠候选角度范围。 |
| `stop_candidate_angle_step_deg` | `15.0` | final-stage 停靠候选角度步长。 |
| `visual_candidate_use_map_search` | `true` | 是否启用 costmap 空闲格搜索候选。 |
| `visual_candidate_search_radius` | `1.5` | map search 初始半径。 |
| `visual_candidate_search_expansions` | `3` | map search 扩展次数。 |
| `visual_candidate_search_radius_scale` | `2.0` | map search 每次扩半径倍数。 |
| `visual_candidate_search_max_radius` | `6.0` | map search 最大半径。 |
| `visual_candidate_clearance_radius` | `0.35` | 候选点安全间隙评分半径。 |
| `visual_candidate_min_target_distance` | `0.35` | 候选点到视觉目标的最小距离。 |
| `visual_candidate_max_checked` | `80` | map search 最多保留候选数。 |
| `visual_candidate_eval_limit` | `18` | 几何/直线候选最多评估数量。 |
| `visual_candidate_map_eval_limit` | `16` | map search 候选最多评估数量。 |
| `visual_final_candidate_eval_limit` | `12` | final-stage 候选最多评估数量。 |
| `visual_candidate_direct_target_fallback` | `true` | 无合适停靠点时允许把视觉点本身作为候选。 |
| `costmap_free_max_value` | `0` | 小于等于该值认为 free。 |
| `costmap_unknown_value` | `-1` | unknown 栅格值。 |
| `costmap_unknown_is_obstacle` | `true` | 是否把 unknown 当障碍。 |

### 视觉重判、恢复和竞态保护

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `rejudge_path_length` | `2.0` | 路径长度小于该值时可触发 final-stage 重判。 |
| `rejudge_direct_distance` | `2.0` | 视觉距离小于该值时可触发 final-stage 重判。 |
| `min_rejudge_interval` | `1.0` | 两次重判最小间隔。 |
| `max_rejudge_count` | `2` | 单次视觉任务最大重判次数。 |
| `visual_rejudge_min_first_stage_sec` | `1.5` | first-stage 启动后至少等待多久才允许重判。 |
| `visual_rejudge_recent_target_age_sec` | `0.6` | 触发重判要求视觉目标足够新。 |
| `visual_rejudge_min_progress` | `0.30` | first-stage 期间至少推进多少才允许部分重判条件生效。 |
| `progress_check_interval` | `2.0` | 视觉进展检查间隔。 |
| `min_progress_distance` | `0.20` | `progress_timeout` 内低于该推进量会进入恢复。 |
| `progress_timeout` | `5.0` | 视觉进展检查窗口。 |
| `max_recovery_retry` | `2` | 非持久恢复模式下最大恢复次数。 |
| `recovery_clear_costmap` | `true` | 视觉恢复时是否清 costmap。 |
| `recovery_middle_goal_distance` | `1.0` | 无可规划候选时，中间恢复 goal 的步长。 |
| `recovery_retry_interval` | `1.0` | 恢复重试间隔。 |
| `visual_retry_until_success` | `true` | 视觉目标仍有效且距离未达标时，允许持续搜索恢复目标。 |
| `visual_failed_pose_exclusion_radius` | `0.30` | 已失败候选点排除半径。 |
| `visual_failed_pose_max_history` | `16` | 记住的失败候选点数量。 |
| `visual_failed_pose_reset_target_distance` | `0.60` | 视觉目标移动超过该值时清空失败候选历史。 |
| `visual_target_latch_sec` | `0.8` | first-stage 刚发 goal 后短时间锁定视觉目标，减少目标抖动。 |
| `visual_target_latch_release_on_plan` | `true` | 收到稳定全局 plan 后释放视觉目标锁定并应用 pending 目标。 |
| `visual_autostart_when_idle` | `true` | 空闲时收到视觉目标自动启动视觉导航。 |
| `visual_autostart_retry_interval` | `0.35` | 自动启动重试间隔。 |
| `visual_cancel_race_grace_sec` | `0.6` | 非批测模式下，cancel/stop 附近新视觉目标的重启保护窗口。 |
| `visual_batch_ignore_cancel_after_target_sec` | `0.35` | 批测模式下，新视觉目标刚到时忽略旧 cancel 的窗口。 |

### 视觉建议速度

| 参数 | 默认值 | 触发距离 |
| --- | --- | --- |
| `visual_far_speed_limit` | `0.35` | 视觉距离大于 `3.0m`。 |
| `visual_mid_speed_limit` | `0.25` | 视觉距离在 `1.5m` 到 `3.0m`。 |
| `visual_near_speed_limit` | `0.15` | 视觉距离在 `1.0m` 到 `1.5m`。 |
| `visual_final_speed_limit` | `0.08` | 视觉距离小于等于 `1.0m`。 |

`/nav_speed_limit` 只是建议输出。实际限速需要底盘控制器或外部速度约束节点订阅并执行。

## 健康检查和验收命令

基础连接：

```bash
rostopic echo -n1 /nav_ready
rostopic echo -n1 /nav_health
rostopic info /nav_goal_simple
rostopic info /nav_goal_point
rosrun tf tf_echo map base_link
```

move_base 接口：

```bash
rostopic info /move_base_node/GlobalPlanner/plan
rosservice info /move_base_node/clear_costmaps
rosservice info /move_base_node/GlobalPlanner/make_plan
```

视觉链路：

```bash
rostopic info /vision_target_point
rostopic echo -n1 /nav_visual_target_valid
rostopic echo -n1 /nav_visual_distance
rostopic echo /nav_event
```

静态语法检查：

```bash
python3 -m py_compile /home/nvidia/catkin_ws/src/nav_adapter_pkg/scripts/nav_adapter.py
xmllint --noout /home/nvidia/catkin_ws/src/nav_adapter_pkg/launch/nav_adapter.launch
```

## 常见问题

### `/nav_ready=false`

先看 `/nav_health`：

- `NO_TF`：检查 `map -> base_link` TF。
- `NO_PLAN`：检查全局规划话题是否和 `global_plan_topic` 一致，或 move_base 是否正在持续发布空 plan。
- `NO_MOVE_BASE`：检查 `/move_base` action server 是否启动；注意节点启动后如果 move_base 重启，需要重启 `nav_adapter`。

### 收到视觉点但不启动

检查：

- `enable_visual_target_mode` 是否为 `true`。
- `/vision_target_point` 的消息类型是否是 `geometry_msgs/PointStamped`。
- `header.frame_id` 是否非空。
- 视觉点 frame 到 `map` 的 TF 是否可用。
- 消息时间戳是否过旧；过旧会触发 `VISUAL_TARGET_STALE_DROPPED`。
- 当前是否有普通导航 goal；普通导航会抑制旧视觉目标自动重启，直到收到新的视觉点。

### 视觉模式一直 `NO_PLAN` 或恢复

重点检查：

- `make_plan_service` 是否存在且服务类型为 `nav_msgs/GetPlan`。
- `map_topic` 是否是 global costmap，而不是空地图或错误命名空间。
- 视觉目标是否落在障碍物、unknown 或地图外。
- `costmap_unknown_is_obstacle=true` 时，unknown 区域不会作为候选停靠点。
- `/nav_event` 中是否反复出现 `VISUAL_NO_PLANNABLE_GOAL`、`VISUAL_NO_PLAN` 或 `VISUAL_NAV_RECOVERY_RETRY`。

### move_base 成功了，但 `/nav_visual_arrived` 还是 false

这是当前设计。视觉模式最终成功条件是：

- `/nav_visual_target_valid=true`。
- `/nav_visual_distance <= success_distance_to_visual_target`。
- `/odom_fusion` 中线速度小于 `success_linear_vel`。
- `/odom_fusion` 中角速度小于 `success_angular_vel`。
- 条件保持 `success_hold_time`，并通过后续停车确认。

因此要同时检查视觉目标刷新、视觉距离和 odom 速度。

### stop/cancel 后机器人不停

节点只向 `cmd_vel_topic` 发布 `geometry_msgs/TwistStamped` 零速度脉冲。确认底盘实际订阅的是这个 topic 和这个消息类型；如果底盘订阅 `geometry_msgs/Twist`，需要外部桥接。

## 版本

- package version: `0.0.2`
- 文档更新日期：2026-06-04
