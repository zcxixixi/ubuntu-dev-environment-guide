# Ubuntu 开发环境安装指南

适用范围：`team` 下的 Rust、Python、ROS 2、ESP32、RK3576/T113 项目。

推荐系统：**Ubuntu 22.04 LTS amd64**。建议准备至少 100 GB 可用磁盘空间。

## 1. 更新系统

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

## 2. 安装基础工具

```bash
sudo apt update
sudo apt install -y \
  git git-lfs openssh-client ca-certificates curl wget jq rsync \
  build-essential cmake ninja-build pkg-config ccache \
  clang clangd gdb unzip zip \
  python3-dev python3-venv python3-pip \
  libssl-dev libzmq3-dev cppzmq-dev \
  libavformat-dev libavcodec-dev libavutil-dev \
  nlohmann-json3-dev libasound2-dev libdbus-1-dev \
  libusb-1.0-0-dev usbutils udev \
  iproute2 iw wpasupplicant hostapd dnsmasq

git lfs install
```

## 3. Git 身份和 GitLab SSH

```bash
git config --global user.name "你的姓名"
git config --global user.email "你的邮箱"

ssh-keygen -t ed25519 -C "你的邮箱"
cat ~/.ssh/id_ed25519.pub
```

把公钥添加到 GitLab 后测试：

```bash
ssh -p 10022 git@192.168.111.62
```

克隆项目：

```bash
git clone ssh://git@192.168.111.62:10022/team/<项目名>.git
```

GitLab 使用内网证书。优先安装 `gitlab-maintain/deploy/client` 中提供的内部 CA，
不要全局关闭 TLS 校验，也不要使用 `sslVerify false`。

## 4. 安装 Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
rustup component add rustfmt clippy
rustc --version
cargo --version
```

仓库 Rust 项目的最低兼容版本为 `1.74.1`。遇到版本兼容问题时：

```bash
rustup toolchain install 1.74.1
rustup override set 1.74.1
```

## 5. 安装 Python、uv 和 Pixi

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
curl -fsSL https://pixi.sh/install.sh | bash
source "$HOME/.local/bin/env"

python3 --version
uv --version
pixi --version
```

Python 项目建议使用 Python 3.11：

```bash
uv venv --python 3.11
source .venv/bin/activate
```

### current-ego-collection

```bash
cd current-ego-collection
uv venv --python 3.11
source .venv/bin/activate
uv pip install -r requirements.txt
uvicorn app.server:app --host 0.0.0.0 --port 8000 --reload
```

### exoskeletons_sensor

该项目优先使用 Pixi，不要手动混装依赖：

```bash
cd exoskeletons_sensor
pixi install
pixi run test:auto
```

## 6. 安装 Node.js

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 20
nvm alias default 20
corepack enable
node --version
pnpm --version
```

Node.js 主要用于 `device-ota` 和 ESP32 Dashboard 的前端构建。

## 7. 安装 ROS 2 Humble

只在需要 `fish_eys_to_apriltag_tracking` 或 ROS 相关项目时安装。

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository universe -y
sudo apt update
sudo apt install -y curl gnupg lsb-release

sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
  | sudo tee /etc/apt/sources.list.d/ros2.list >/dev/null

sudo apt update
sudo apt install -y ros-humble-desktop python3-rosdep python3-colcon-common-extensions
sudo rosdep init || true
rosdep update
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
source /opt/ros/humble/setup.bash
```

构建 ROS 项目：

```bash
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
```

## 8. ESP32 工具

`exoskeletons_sensor` 使用 Pixi 自动准备 PlatformIO。进入项目后执行：

```bash
pixi install
pixi run build
pixi run test:firmware
```

`ir_imu_ble_esp32` 也使用 PlatformIO。首次编译：

```bash
pio run
```

烧录前确认串口权限：

```bash
sudo usermod -aG dialout "$USER"
```

注销并重新登录后，再使用 `/dev/ttyACM*` 或 `/dev/ttyUSB*`。

## 9. 验证基础环境

```bash
git --version
cmake --version
gcc --version
rustc --version
python3 --version
uv --version
pixi --version
node --version
pnpm --version
```

## 10. 芯片 SDK 项目说明

以下项目不能只靠通用 Ubuntu 包完成：

- `allwinner_t113_sdk`
- `rk3576_sdk`
- `rk3576_manifest`
- `quad_cam_streamer`
- `5sdcard_upload`
- `3sdcard_upload`

它们还需要对应的芯片 SDK、交叉编译器和实际板卡。先完成本文基础环境，
再根据具体板卡安装 SDK，避免把 Rockchip/Allwinner 的目标系统库错误安装到主机。

## 11. 推荐上手顺序

```text
current-ego-collection
  -> device-ota
  -> fish_eys_to_apriltag_tracking
  -> exoskeletons_sensor
  -> i2rt
  -> RK3576 / T113 SDK 项目
```

