# X2Ultra 迁移开发流程

目标：在远程高性能主机上先跑通 `Hiking in the Wild` / Project Instinct 的 G1 parkour 例程，然后在本机创建一个新的 GitHub 开发仓库，把当前三个上游仓库复制进去，作为灵犀机器人 X2Ultra 的迁移开发主仓库。

当前工作区已有：

```bash
/home/suzumiyaharuhi/instinct
├── InstinctLab
├── instinct_rl
├── omniretargeting
└── X2_URDF-v1.3.0
    ├── x2_ultra.xml
    ├── x2_ultra.urdf
    ├── x2_ultra_simple_collision.urdf
    └── meshes/
```

## 1. 推荐新仓库结构

建议新建一个独立 GitHub 仓库，例如：

```bash
instinct-x2ultra
```

推荐目录：

```bash
instinct-x2ultra/
├── README.md
├── Env.md
├── X2Ultra_Migration.md
├── third_party/
│   ├── InstinctLab/
│   ├── instinct_rl/
│   └── omniretargeting/
├── robots/
│   └── x2_ultra/
│       ├── x2_ultra.xml
│       ├── x2_ultra.urdf
│       ├── x2_ultra_simple_collision.urdf
│       ├── scene.xml
│       ├── package.xml
│       └── meshes/
├── scripts/
│   ├── sync_from_upstream.sh
│   ├── train_x2_parkour.sh
│   ├── play_x2_parkour.sh
│   └── export_x2_onnx.sh
└── docs/
    ├── remote_training.md
    ├── x2_asset_notes.md
    ├── sim_to_real_checklist.md
    └── changelog.md
```

这样做的好处：

- `third_party/` 保留原始三仓库结构，便于后续同步上游。
- `robots/x2_ultra/` 放机器人资产，不污染 G1 资产目录。
- 迁移代码初期可以直接改 `third_party/InstinctLab`，等稳定后再考虑拆成干净 patch。
- 高性能主机和本机使用同一个 GitHub 仓库同步，减少手工拷贝。

## 2. 创建新仓库

在本机创建：

```bash
mkdir -p ~/Dev/instinct-x2ultra
cd ~/Dev/instinct-x2ultra
git init
```

复制当前三个仓库和 X2 资产：

```bash
mkdir -p third_party robots/x2_ultra

rsync -a --exclude .git /home/suzumiyaharuhi/instinct/InstinctLab third_party/
rsync -a --exclude .git /home/suzumiyaharuhi/instinct/instinct_rl third_party/
rsync -a --exclude .git /home/suzumiyaharuhi/instinct/omniretargeting third_party/
rsync -a /home/suzumiyaharuhi/instinct/X2_URDF-v1.3.0/ robots/x2_ultra/

cp /home/suzumiyaharuhi/instinct/Env.md .
cp /home/suzumiyaharuhi/instinct/X2Ultra_Migration.md .
```

建议启用 Git LFS，避免 mesh 或大模型把 Git 仓库拖慢：

```bash
git lfs install
git lfs track "*.STL" "*.stl" "*.dae" "*.obj" "*.usd" "*.usda" "*.usdc" "*.pt" "*.pth" "*.onnx" "*.npz"
git add .gitattributes
```

初始提交：

```bash
git add .
git commit -m "Initial X2Ultra Project Instinct migration workspace"
```

连接 GitHub：

```bash
git remote add origin git@github.com:<your-org-or-user>/instinct-x2ultra.git
git push -u origin main
```

## 3. 环境安装路径变化

新仓库使用 `third_party/` 后，安装命令相应改变：

```bash
cd ~/Dev/instinct-x2ultra
conda activate instinct

python -m pip install -e third_party/instinct_rl
python -m pip install -e third_party/InstinctLab/source/instinctlab
python -m pip install -e third_party/omniretargeting
```

训练和 play 进入：

```bash
cd ~/Dev/instinct-x2ultra/third_party/InstinctLab
```

## 4. 远程高性能主机开发流

本机负责轻量开发、提交、文档、资产管理；远程主机负责 Isaac Sim 训练和长时间实验。

推荐流程：

```bash
# 本机
git add .
git commit -m "Add X2 asset scaffold"
git push

# 远程高性能主机
git clone git@github.com:<your-org-or-user>/instinct-x2ultra.git
cd instinct-x2ultra
git lfs pull
conda activate instinct
python -m pip install -e third_party/instinct_rl
python -m pip install -e third_party/InstinctLab/source/instinctlab
```

远程训练日志不要直接全量提交到 Git。建议：

```bash
third_party/InstinctLab/logs/
```

保留在远程主机，通过 `rsync` 拉取关键 checkpoint、TensorBoard summary、ONNX。

## 5. X2Ultra 与当前 G1 任务的关键差异

当前 G1 parkour 任务入口：

```bash
third_party/InstinctLab/source/instinctlab/instinctlab/tasks/parkour/config/g1/g1_parkour_target_amp_cfg.py
```

X2Ultra 资产：

```bash
robots/x2_ultra/x2_ultra.xml
robots/x2_ultra/x2_ultra.urdf
robots/x2_ultra/x2_ultra_simple_collision.urdf
```

从 `x2_ultra.xml` 和 `x2_ultra.urdf` 看，X2Ultra 的命名与 G1 很接近：

- `pelvis`
- `torso_link`
- `left_hip_pitch_joint`
- `left_hip_roll_joint`
- `left_hip_yaw_joint`
- `left_knee_joint`
- `left_ankle_pitch_joint`
- `left_ankle_roll_joint`
- 右腿同名镜像
- `waist_yaw_joint`
- `waist_pitch_joint`
- `waist_roll_joint`
- 左右肩、肘、腕
- 额外有 `head_yaw_joint`、`head_pitch_joint`

主要差异：

| 项目 | 当前 G1 parkour | X2Ultra |
|---|---|---|
| 动作维度 | G1 29 DoF | X2Ultra 31 motor DoF，包含 head yaw/pitch |
| 根 link | torso-base G1 版本中以 `torso_link` 为 prim path | X2 XML/URDF 有 `pelvis` 根，`torso_link` 在腰部之后 |
| 足部碰撞 | G1 使用 popsicle/shoe 版本 | X2 XML 足部已有多 sphere collision 点 |
| 相机 | G1 task 用 torso/head nominal camera offset | X2 URDF 有 `rgbd_head_front`、`stereo_head_front` 等 fixed links，但 MJCF 中部分视觉相机 mesh 被注释 |
| actuator 参数 | G1 使用 `beyondmimic_*_actuators` | X2 需要独立 stiffness/damping/effort/velocity/delay 配置 |
| motion retarget | G1 motion reference link mapping 已写死 | X2 需要重新配置 link_of_interests、joint mapping、左右对称 mapping |

## 6. 迁移代码优先级

### P0：先保持 G1 baseline 可跑

不要一开始就改 X2。先在远程主机跑通：

```bash
cd third_party/InstinctLab
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=128 \
  --max_iterations=2 \
  --run_name=baseline_smoke
```

这一步确认 Isaac Sim、Isaac Lab、仓库复制、Python editable install 都没问题。

### P1：导入 X2Ultra 资产到 Isaac Lab

新增类似文件：

```bash
third_party/InstinctLab/source/instinctlab/instinctlab/assets/x2_ultra.py
```

目标：

- 定义 `X2_ULTRA_CFG`
- 引用 `robots/x2_ultra/x2_ultra_simple_collision.urdf` 或复制到 InstinctLab asset resources 下
- 配置 actuator groups
- 配置 init pose
- 配置关节默认位置
- 配置左右对称 joint mapping
- 配置 link 列表

初期建议用 `x2_ultra_simple_collision.urdf`，因为训练更稳定、碰撞更轻。

### P2：复制 G1 parkour 配置为 X2 parkour

新增目录：

```bash
third_party/InstinctLab/source/instinctlab/instinctlab/tasks/parkour/config/x2/
```

从 G1 复制：

```bash
third_party/InstinctLab/source/instinctlab/instinctlab/tasks/parkour/config/g1/
```

改为：

```bash
x2_parkour_target_amp_cfg.py
agents/instinct_rl_amp_cfg.py
__init__.py
```

注册新任务，例如：

```python
Instinct-Parkour-Target-Amp-X2-v0
Instinct-Parkour-Target-Amp-X2-Play-v0
```

### P3：先解决动作维度

X2Ultra 有 31 个 motor DoF。当前 G1 策略是 29 DoF。

两种路线：

1. `31 DoF 全控制`：把 head yaw/pitch 纳入 action。
   - 优点：模型与真实全身一致。
   - 缺点：头部动作会影响视觉输入，需要额外约束和随机化。

2. `29 DoF 控制 + 固定头部`：先锁定/覆盖 head yaw/pitch，仅训练身体。
   - 优点：最接近 G1 baseline，迁移速度快。
   - 缺点：真实机器人头部感知姿态需要额外管理。

建议第一阶段采用第 2 条：固定头部，先让腿、腰、手臂、深度感知、terrain、edge penalty 跑通。稳定后再放开 head joints。

### P4：相机坐标系适配

论文和当前 G1 parkour 依赖前向深度图。X2 URDF 中有：

```bash
rgbd_head_front
stereo_head_front
rgb_head_center
rgb_head_rear
lidar_chest_front
```

需要确定真机最终使用哪个深度源。训练侧应让 `NoisyGroupedRayCasterCameraCfg` 绑定到对应 head/camera link，而不是继续使用 G1 的 torso/head offset。

要检查：

- 相机 parent link
- 相机相对头部坐标
- 朝向是否为 Isaac Lab ray caster 所需 convention
- 输出尺寸是否继续使用论文里的 64x36 -> crop 36x18
- 真实相机是否类似 RealSense D435i，噪声模型是否需要换参数

### P5：motion reference / AMP 数据

当前 G1 parkour 使用：

```bash
motion_reference_cfg = MotionReferenceManagerCfg(...)
link_of_interests=[...G1 links...]
symmetric_augmentation_joint_mapping=...
```

X2 需要：

- X2 的 `robot_model_path`
- X2 的 `link_of_interests`
- X2 的 joint order
- X2 的左右对称 joint mapping
- X2 的 AMASS/GMR/omniretargeting 输出格式

因为 X2 命名与 G1 很接近，可以先沿用 link 名：

```python
[
    "pelvis",
    "torso_link",
    "left_shoulder_roll_link",
    "right_shoulder_roll_link",
    "left_elbow_link",
    "right_elbow_link",
    "left_wrist_yaw_link",
    "right_wrist_yaw_link",
    "left_hip_roll_link",
    "right_hip_roll_link",
    "left_knee_link",
    "right_knee_link",
    "left_ankle_roll_link",
    "right_ankle_roll_link",
]
```

但必须用 X2 模型实际 joint order 验证 mapping。

## 7. 推荐里程碑

### Milestone A：仓库与 G1 baseline

完成标准：

- 新 GitHub 仓库可 clone。
- 三个上游仓库已复制到 `third_party/`。
- `Env.md` 可在远程主机复现安装。
- G1 parkour smoke test 通过。

### Milestone B：X2 asset smoke

完成标准：

- Isaac Lab 能加载 X2 URDF。
- 机器人能 spawn 到地面上。
- joint names、body names、action dim 输出正确。
- 不训练，仅 `--no_resume` play 可显示 X2。

### Milestone C：X2 flat locomotion

完成标准：

- 先不加复杂 parkour。
- 在平地或简单 rough terrain 上训练 X2 站立/慢走。
- action scale、PD gains、termination、root height 可用。

### Milestone D：X2 parkour perceptive

完成标准：

- 深度相机观测可用。
- terrain edge detector 可用。
- foot volume points 与 X2 足部位置对齐。
- Flat patch command 可用。
- AMP reference 数据接入。

### Milestone E：ONNX 与真机接口

完成标准：

- X2 policy 可导出 ONNX。
- ONNX 输入输出维度固定。
- 与 X2 onboard 控制链路对齐：观测顺序、动作顺序、单位、限幅、PD/关节模式、频率。

## 8. 真机迁移风险清单

必须逐项确认：

- 训练 action joint order 与真机控制 joint order 完全一致。
- URDF/MJCF 坐标系与真机 IMU 坐标系一致。
- policy 输出是关节目标位置，不是 torque。
- 真机 PD gains 与仿真 actuator 配置匹配或有等效映射。
- 观测归一化参数、历史帧长度、深度 crop/resize 与训练一致。
- ONNX 输入张量切片顺序与 `play.py`/训练一致。
- head/camera link 在训练和真机中相对姿态一致。
- 实机安全限幅、急停、跌倒检测、速度限制先保守配置。

## 9. 不建议一开始做的事

- 不要直接把 G1 checkpoint 拿去 X2 真机跑。
- 不要一开始就追求 2.5 m/s。
- 不要在动作维度、关节顺序没验证前导出部署。
- 不要把训练 logs、完整 datasets、所有 checkpoint 全部提交到 Git。
- 不要同时改 `instinct_rl` 算法和 X2 资产。先让资产和任务跑通。

## 10. 当前下一步

建议马上做三件事：

1. 创建 `instinct-x2ultra` GitHub 仓库，并按本文档复制三仓库和 X2 资产。
2. 在远程主机跑 G1 parkour smoke test，确认原始例程可复现。
3. 在新仓库里新增 `assets/x2_ultra.py` 和 `tasks/parkour/config/x2/`，先实现 X2 asset smoke test。

