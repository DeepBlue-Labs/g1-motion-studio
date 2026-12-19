# Unitree G1 29 自由度动作数据工作台

把视频转换得到的 G1 动作导入工作台，调整脚步、关节和节奏，再把同一个格斗式接到动作两端。可以一边对照原动作，一边检查支撑脚和出拳时机，最后导出 50 Hz 的 NPZ 训练数据。

**[下载 Windows 版](https://github.com/DeepBlue-Labs/g1-motion-studio/releases/download/v1.1.0-preview.1/G1-Studio-Windows-x64-v1.1.0-preview.1.zip)　·　[下载 Ubuntu 版](https://github.com/DeepBlue-Labs/g1-motion-studio/releases/download/v1.1.0-preview.1/G1-Studio-Ubuntu-x64-v1.1.0-preview.1.tar.gz)　·　[查看发行说明](https://github.com/DeepBlue-Labs/g1-motion-studio/releases/tag/v1.1.0-preview.1)**

![wx133 第 113 帧的同步对比。左侧为编辑后的动作，右侧为按时间对齐的原动作，最右侧为姿态细调面板](compare.png)

**从 526 帧到 626 帧**　上图用 wx133 演示首尾帧覆盖。开头增加 5 帧保持和 45 帧过渡，结尾增加 45 帧过渡和 5 帧保持。合成后的第 113 帧，对应原动作第 63 帧。这样可以直接判断原动作的出拳节奏有没有被改动。

[首次运行](#首次运行) · [选择编辑方式](#选择编辑方式) · [跟做一次首尾帧覆盖](#跟做一次首尾帧覆盖) · [导出与检查](#导出与检查) · [常见问题](#常见问题) · [来源与许可](#来源与许可)

## 首次运行

本地预览版 **v1.1.0-preview.1** 自带 MuJoCo、G1 模型、28 cm 标准格斗式和两个培训动作。下载后可以离线使用，无需注册、安装开发环境或连接机器人。请使用支持 WebGL 2 的新版 Edge、Chrome 或 Chromium。

| 电脑系统 | 下载一个对应的程序包 | 解压后运行 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows ZIP · 56.8 MiB](https://github.com/DeepBlue-Labs/g1-motion-studio/releases/download/v1.1.0-preview.1/G1-Studio-Windows-x64-v1.1.0-preview.1.zip) | `G1-Studio.exe` |
| Ubuntu 桌面 x86_64，建议 22.04 LTS 起 | [Ubuntu tar.gz · 66.4 MiB](https://github.com/DeepBlue-Labs/g1-motion-studio/releases/download/v1.1.0-preview.1/G1-Studio-Ubuntu-x64-v1.1.0-preview.1.tar.gz) | `G1-Studio` |

> 在 [Releases](https://github.com/DeepBlue-Labs/g1-motion-studio/releases/tag/v1.1.0-preview.1) 的 **Assets** 下选择文件名以 `G1-Studio-` 开头的包。GitHub 的 **Code → Download ZIP** 和 **Source code** 仅包含本仓库的文档、图片与校验清单。

### Windows

1. 下载 ZIP，右键选择 **全部解压**。保留 `runtime`、`licenses` 和启动程序的相对位置。
2. 打开解压后的文件夹，双击 **G1-Studio.exe**。运行期间保持启动窗口开启。
3. 浏览器会自动打开工作台。关闭网页后可点 **再次打开工作台**。退出前先保存并导出作品，再点启动窗口的 **退出工作台**。

预览程序尚未做 Windows 发行者签名。建议先按下方步骤校验下载文件。

### Ubuntu

在终端执行 `uname -m`，输出为 `x86_64` 时选用此包。ARM64 和 Jetson 暂未适配。

把压缩包解压到个人主目录，双击 **G1-Studio** 并选择运行。若文件管理器未提供运行选项，可在压缩包所在目录打开终端，执行以下命令。

```bash
tar -xzf G1-Studio-Ubuntu-x64-v1.1.0-preview.1.tar.gz -C "$HOME"
cd "$HOME/G1-Studio-Ubuntu-x64-v1.1.0-preview.1"
./G1-Studio
```

无需 `sudo`。请保留启动窗口或终端。退出前先保存和下载作品，再点击 **退出工作台**，或在解压后的程序目录另开终端执行 `./G1-Stop`。从终端启动时也可按 `Ctrl+C`。

两个系统都在本机运行。若浏览器没有自动打开，请在程序启动后手动访问 [http://127.0.0.1:8766/](http://127.0.0.1:8766/)。

<details>
<summary>如何校验下载文件</summary>

在下载目录执行对应系统的命令，将输出与 [SHA256SUMS.txt](SHA256SUMS.txt) 中同名文件的校验值逐字核对。若不一致，请重新下载。

Windows PowerShell

```powershell
Get-FileHash -Algorithm SHA256 .\G1-Studio-Windows-x64-v1.1.0-preview.1.zip
```

Ubuntu

```bash
sha256sum G1-Studio-Ubuntu-x64-v1.1.0-preview.1.tar.gz
```

</details>

## 选择编辑方式

![工作台首页的四个编辑入口、三维姿态预览、示例下载区和本地导入区](home.png)

| 想完成的任务 | 从哪里开始 | 操作要点 |
| --- | --- | --- |
| 复用一套预备姿势 | 编辑标准格斗式 | 选择已有模板，或点“导入动作并选取姿态”。调整腿距、脚尖朝向、骨盆和上身后另存 |
| 保留原来的起止动作 | 单独编辑动作 | 先预览再剪辑。可以逐帧修改、调速、锁定部位、粘贴局部姿态和修正接地 |
| 统一多个动作的首尾 | 动作首尾帧覆盖 | 选姿态和动作，再选全身或指定部位。需要保留上身节奏时，可只选择腿部并对照原动作检查 |
| 继续修改或下载 | 草稿与保存结果 | 在草稿中继续编辑，在保存结果中下载 NPZ |
| 先确认文件是否适配 | NPZ 数据查看器 | 选择文件并运行检查，查看字段、维度和关节顺序 |

**使用自己的动作**　将 NPZ 拖入首页的导入区，或点“从本地选择文件”。本版按 G1 的 29 个关节、30 个刚体、50 Hz 数据格式处理，单个文件 3–3000 帧，最大 25 MB。第一次使用建议先用内置示例跑通流程。

## 跟做一次首尾帧覆盖

1. **选择动作。** 进入“动作首尾帧覆盖”，只选 `wx133.npz`，选择“标准格斗式 · 28 cm（培训模板）”。
2. **设置过渡。** 选择全身、自动换步、对齐起点和朝向，勾选自动调整重心。每端过渡设为 **0.9 秒**，每端保持 **5 帧**。
3. **处理轻微超限。** wx133 原始第 195 帧右踝滚转角约超限 0.0064°。本例可选择自动修正 0.1° 以内的轻微超限，修正只用于生成的副本。帧号从 0 开始。
4. **检查动作。** 生成后打开编辑器，开启原动作对比。拖动视角、滚轮缩放，切换正面、侧面和脚部视角，逐帧看支撑脚是否滑动、抬脚是否保留。
5. **练习单帧微调。** 定位到第 113 帧，选左臂，将左腕滚转角调低约 0.57°，两侧缓冲帧设为 0。用撤销和重做对比变化，再点“保存到转换结果”。

第二次练习换成 wx145，每端过渡改为 **1.2 秒**。其他设置保持一致。

| 动作 | 原始帧数 | 每端增加 | 预期总帧数 | 播放时长 |
| --- | ---: | --- | ---: | ---: |
| wx133 | 526 | 45 帧过渡 + 5 帧保持 | 626 | 12.52 秒 |
| wx145 | 536 | 60 帧过渡 + 5 帧保持 | 666 | 13.32 秒 |

## 导出与检查

回到 **草稿与保存结果 → 保存结果**，找到刚才保存的作品并点击 **下载 NPZ**。在首页打开 **NPZ 数据查看器**，选择刚下载的文件，点击 **运行检查**。请核对文件名、总帧数、采样率及关节顺序。

![查看器回读 wx133 导出结果，显示 626 帧、50 Hz、29 个关节和 30 个刚体，九项检查通过](viewer.png)

<details>
<summary>训练程序读取的九个字段</summary>

下表的 T 为总帧数。

| 字段 | 形状 | 含义 |
| --- | --- | --- |
| `fps` | 标量 | 采样率 |
| `joint_names` | 29 | 关节顺序 |
| `joint_pos`、`joint_vel` | T × 29 | 关节位置和速度 |
| `body_names` | 30 | 刚体顺序 |
| `body_pos_w` | T × 30 × 3 | 世界坐标系下的刚体位置 |
| `body_quat_w` | T × 30 × 4 | 刚体姿态四元数 |
| `body_lin_vel_w`、`body_ang_vel_w` | T × 30 × 3 | 刚体线速度和角速度 |

</details>

两个示例均在 Windows 和 Ubuntu 22.04 无桌面虚拟机上完成编辑与导出对照，同参数下两端对应 NPZ 的 SHA-256 一致。Ubuntu 桌面双击启动和显卡渲染尚待实机验证。接地显示和重心估算用于检查参考动作，实际策略的闭环跟踪、扭矩和支撑稳定性仍需在部署前单独验证。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| Ubuntu 提示权限不够 | 在主目录重新解压。校验通过后，如仍缺执行权限，在程序目录执行 `chmod +x G1-Studio G1-Stop runtime/node`，再运行 `./G1-Studio` |
| 端口 8766 被占用 | 查看是否已启动工作台。多个副本请依次运行 |
| 网页打开但看不到模型 | 检查浏览器 WebGL 2 和图形加速，确认整个程序包已解压，尤其是 `runtime` 文件夹 |
| 上次的作品不见了 | 使用相同的浏览器配置和本机地址。草稿和结果保存在当前浏览器的站点数据中，避免无痕模式和清除站点数据 |
| 多人共用或要换电脑 | 每位学员使用单独的系统账号或浏览器配置。换电脑前先下载 NPZ 再导入，编辑历史留在原浏览器 |

## 来源与许可

本仓库提供培训用的闭源程序下载、教程和示例说明。运行时在本机完成动作计算。本地版无需登录，未接入在线学员管理。

- 视频转动作可参考 [video2motion](https://github.com/DeepBlue-Labs/video2motion)，训练与部署可参考 [supermimic_ufo_ws](https://github.com/DeepBlue-Labs/supermimic_ufo_ws) 和 [g1-deployment](https://github.com/DeepBlue-Labs/g1-deployment)。
- 三维预览使用 [MuJoCo](https://github.com/google-deepmind/mujoco) 和 [Three.js](https://github.com/mrdoob/three.js)，G1 模型来自 [mjlab](https://github.com/mujocolab/mjlab)。第三方版权、许可和模型修改说明随包保存在 `licenses` 目录中。
