# Ubuntu 22.04 + RTX 5070 Ti 环境配置与训练流程单

本文档记录当前工作区进度下，如何在 Ubuntu 22.04 + RTX 5070 Ti 机器上配置环境、训练 `Hiking in the Wild` 对应的 parkour 策略、play 训练结果，并导出 ONNX。

当前工作区假定为：

```bash
/home/suzumiyaharuhi/instinct
├── InstinctLab
├── instinct_rl
└── omniretargeting
```

当前最对应 `Hiking in the Wild` 论文训练侧实现的任务是：

```bash
Instinct-Parkour-Target-Amp-G1-v0
```

主要代码位置：

```bash
InstinctLab/source/instinctlab/instinctlab/tasks/parkour
```

## 0. 硬件与版本

目标环境：

- 系统：Ubuntu 22.04
- 显卡：NVIDIA RTX 5070 Ti
- Python：3.11
- Isaac Sim：5.1.0
- Isaac Lab：2.3.2，当前仓库 README 指定 commit 为 `37ddf626871758333d6ed89cf64ad702aef127d0`

RTX 50 系列需要较新的 NVIDIA Linux 驱动。安装驱动后先重启，再检查：

```bash
nvidia-smi
```

确认：

- 能看到 RTX 5070 Ti。
- 没有 driver/library mismatch。
- 没有 `No devices were found`。

如果 Isaac Sim 启动崩溃，优先排查显卡驱动和图形栈，不要先调仓库代码。

## 1. 安装系统依赖

```bash
sudo apt update
sudo apt install -y git git-lfs curl wget build-essential cmake ninja-build \
  libgl1 libglib2.0-0 libx11-6 libxext6 libxrender1 libsm6 libegl1 \
  libxrandr2 libxinerama1 libxcursor1 libxi6 libxkbcommon-x11-0 ffmpeg
git lfs install
```

## 2. 创建 Python 环境

建议使用 conda/mamba，避免系统 Python 污染 Isaac Sim / Isaac Lab 环境。

```bash
conda create -n instinct python=3.11 -y
conda activate instinct
python -m pip install --upgrade pip setuptools wheel
```

后续命令默认都在 `conda activate instinct` 后执行。

## 3. 安装 Isaac Sim 5.1.0

按 NVIDIA 官方 Isaac Sim 5.1.0 安装流程安装。安装完成后先验证 Isaac Sim：

```bash
python -c "from isaacsim import SimulationApp; app = SimulationApp({'headless': True}); print('Isaac Sim OK'); app.close()"
```

如果这里失败，先修 Isaac Sim，不继续安装 Project Instinct。

## 4. 安装 Isaac Lab 2.3.2

Isaac Lab 建议放在当前工作区外面，例如：

```bash
cd ~/Dev
git clone https://github.com/isaac-sim/IsaacLab.git
cd IsaacLab
git checkout 37ddf626871758333d6ed89cf64ad702aef127d0
```

安装：

```bash
./isaaclab.sh --install
```

验证：

```bash
python -c "import isaaclab; import isaaclab_tasks; print('Isaac Lab OK')"
```

## 5. 安装当前工作区

回到当前仓库根目录：

```bash
cd /home/suzumiyaharuhi/instinct
```

安装 RL 算法库：

```bash
python -m pip install -e instinct_rl
```

安装 Isaac Lab 扩展：

```bash
python -m pip install -e InstinctLab/source/instinctlab
```

可选：如果需要动作重定向，再安装 `omniretargeting`：

```bash
python -m pip install -e omniretargeting
```

验证：

```bash
python -c "import instinct_rl; import instinctlab; print('Project Instinct imports OK')"
```

## 6. 配置 Parkour 参考动作数据

训练前需要配置参考 motion 数据路径。文件：

```bash
InstinctLab/source/instinctlab/instinctlab/tasks/parkour/config/g1/g1_parkour_target_amp_cfg.py
```

重点修改 `AmassMotionCfg`：

```python
class AmassMotionCfg(AmassMotionCfgBase):
    path = os.path.expanduser("~/Datasets")
    filtered_motion_selection_filepath = os.path.expanduser("~/Datasets/parkour_motion_without_run.yaml")
```

需要确认：

- `path` 指向参考动作数据目录。
- `filtered_motion_selection_filepath` 指向 parkour motion 筛选 YAML。

如果路径错误，通常会在 `motion_reference` 初始化阶段报错。

## 7. 冒烟测试

先用小规模环境确认安装、任务注册、motion 数据、terrain、camera、volume points 都能跑通。RTX 5070 Ti 不建议一上来直接跑默认 `4096` 个环境。

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=128 \
  --max_iterations=2 \
  --run_name=smoke_5070ti
```

期望现象：

- Isaac Sim headless 启动。
- 任务 `Instinct-Parkour-Target-Amp-G1-v0` 被找到。
- terrain、camera、leg volume points、motion reference、AMP observation 初始化成功。
- 生成日志目录：

```bash
InstinctLab/logs/instinct_rl/g1_parkour/
```

冒烟测试不通过时，不要直接开长训练。

## 8. 正式训练

当前 parkour 默认配置：

- `num_envs = 4096`
- `max_iterations = 30000`
- experiment folder：`g1_parkour`
- algorithm：`WasabiPPO`
- policy：depth encoder + MoE actor critic

RTX 5070 Ti 建议先从 `1024` 个环境开始：

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=1024 \
  --run_name=parkour_5070ti
```

显存稳定后可以加到 `2048`：

```bash
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=2048 \
  --run_name=parkour_5070ti_2048
```

如果机器能承受默认配置，可以不传 `--num_envs`：

```bash
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --run_name=parkour_full
```

训练日志位置：

```bash
InstinctLab/logs/instinct_rl/g1_parkour/<timestamp>_<run_name>/
```

查看 TensorBoard：

```bash
tensorboard --logdir /home/suzumiyaharuhi/instinct/InstinctLab/logs/instinct_rl/g1_parkour
```

## 9. 继续训练

从已有 run 继续：

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=1024 \
  --resume \
  --load_run=<run_folder_name> \
  --checkpoint=model_<iteration>.pt \
  --run_name=resume_5070ti
```

示例：

```bash
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=1024 \
  --resume \
  --load_run=20260515_120000_parkour_5070ti \
  --checkpoint=model_5000.pt
```

如果不传 `--checkpoint`，脚本会按 Isaac Lab 的 checkpoint helper 逻辑查找默认/最新 checkpoint。

## 10. Play 训练结果

使用 parkour 专用 play 脚本：

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=<run_folder_name> \
  --num_envs=10
```

指定 checkpoint：

```bash
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=<run_folder_name> \
  --checkpoint=model_<iteration>.pt \
  --num_envs=10
```

如果 run 不在默认日志目录下，可以传绝对路径：

```bash
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=/absolute/path/to/run_folder \
  --checkpoint=model_<iteration>.pt \
  --num_envs=10
```

录制视频：

```bash
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=<run_folder_name> \
  --checkpoint=model_<iteration>.pt \
  --num_envs=10 \
  --video \
  --video_length=3000
```

视频输出：

```bash
InstinctLab/logs/instinct_rl/g1_parkour/<run_folder>/videos/play/
```

## 11. 键盘控制 Play

parkour 专用 play 脚本支持键盘控制。开启后会强制单环境：

```bash
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=<run_folder_name> \
  --checkpoint=model_<iteration>.pt \
  --keyboard_control
```

按键逻辑来自脚本：

- `W`：增加前向速度命令。
- `S`：清零角速度命令。
- `F`：设置正向角速度。
- `G`：设置反向角速度。
- `X`：清零全部命令。

## 12. 不加载 checkpoint 只看环境

用于确认环境能启动，不代表策略性能：

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --no_resume \
  --num_envs=10
```

此时 policy 是未训练状态。

## 13. 导出 ONNX

ONNX 导出必须使用 `--num_envs=1`：

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=<run_folder_name> \
  --checkpoint=model_<iteration>.pt \
  --num_envs=1 \
  --exportonnx \
  --useonnx
```

导出目录：

```bash
InstinctLab/logs/instinct_rl/g1_parkour/<run_folder>/exported/
```

该 ONNX 是给 onboard 部署流程使用的策略文件。完整真机运行侧通常还需要 `instinct_onboard` 一类仓库或额外部署代码。

## 14. 常见问题排查

### Isaac Sim import 失败

先检查：

```bash
nvidia-smi
python -c "from isaacsim import SimulationApp; app = SimulationApp({'headless': True}); app.close()"
```

这一步失败时，优先修 Isaac Sim / 驱动 / Python 环境。

### 找不到任务

确认从 `InstinctLab` 目录运行，并重新安装扩展：

```bash
cd /home/suzumiyaharuhi/instinct/InstinctLab
python -m pip install -e source/instinctlab
python -c "import instinctlab.tasks; print('tasks imported')"
```

### Motion reference 报错

检查：

```bash
InstinctLab/source/instinctlab/instinctlab/tasks/parkour/config/g1/g1_parkour_target_amp_cfg.py
```

重点是：

```python
path = ...
filtered_motion_selection_filepath = ...
```

### CUDA out of memory

降低环境数：

```bash
--num_envs=512
```

再逐步增加到 `1024`、`2048`、`4096`。

### ONNX 导出断言失败

确认导出时使用：

```bash
--num_envs=1 --exportonnx --useonnx
```

### Play 找不到 checkpoint

`--load_run` 默认从这里找：

```bash
InstinctLab/logs/instinct_rl/g1_parkour/
```

如果不在默认目录，传 run folder 的绝对路径。

## 15. 最短可执行流程

Isaac Sim 和 Isaac Lab 已经安装好之后，最短流程如下：

```bash
conda activate instinct

cd /home/suzumiyaharuhi/instinct
python -m pip install -e instinct_rl
python -m pip install -e InstinctLab/source/instinctlab

cd /home/suzumiyaharuhi/instinct/InstinctLab
python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=128 \
  --max_iterations=2 \
  --run_name=smoke_5070ti

python scripts/instinct_rl/train.py \
  --headless \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --num_envs=1024 \
  --run_name=parkour_5070ti

python source/instinctlab/instinctlab/tasks/parkour/scripts/play.py \
  --task=Instinct-Parkour-Target-Amp-G1-v0 \
  --load_run=<run_folder_name> \
  --num_envs=10
```
