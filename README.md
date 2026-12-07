# vision-automation-lab

本地视觉自动化 Agent：Mac 通过 USB HDMI 采集卡（UVC）读取游戏画面，
OpenCV 做状态识别，状态机驱动流程，控制器接口预留实体按键设备。

> 仅用于你拥有并授权的单机游戏环境做自动化测试与实验。

## 说明

- 仓库名 / 发行名：`vision-automation-lab`
- Python 导入名：`vision_agent`

## 环境

- Python 3.12（由 uv 管理，venv 位于 `.venv/`）
- macOS / arm64
- OpenCV 5.1，AVFoundation + FFMPEG 后端

## 快速开始

```bash
source .venv/bin/activate
python -m pytest
```

