# TinyASR Studio (`tinyasr-gui`)

**TinyASR Studio** 是一款基于 Rust 和 Dioxus Desktop（样式由 `encre-css` 驱动）构建的**完全离线**桌面语音转文字与全局听写应用，底层使用 [`tinyasr`](https://github.com/dkaraush/tinyasr) 语音识别引擎。

它提供**英文和波斯文（فارسی）**双语界面，支持直接加载本地模型文件（`.tzf` 和 `.tzf.gz`）。

---

## 核心特性

- **100% 本地推理**：语音识别完全在本地 CPU 上运行，采用量化 `int4`/`int8` Zipformer2 SIMD 推理与 Silero VAD 神经网络做语音活动检测。任何音频都不会离开你的电脑。
- **双语界面（English & فارسی）**：工作区与系统托盘菜单可在英文（`LTR`）与波斯文（`RTL`）之间即时切换。
- **本地与远程模型（`.tzf` & `.tzf.gz`）**：
  - 可直接从磁盘加载本地 `.tzf` / `.tzf.gz` 模型文件（以及本地 `silero_vad.onnx` / `.onnx.gz` 或自定义模型目录），带文件头校验，并自动检测语言元数据。
  - 也可按需从 [`dkaraush/tinyasr`](https://github.com/dkaraush/tinyasr) 下载量化多语言模型，实时显示进度，可随时取消。
- **将文字写入当前应用**：
  - 直接输入与键盘布局无关的 Unicode 文本（X11 使用 `XTest`，Wayland 回退到 `wtype`，Windows 使用 `Win32 SendInput`），或通过剪贴板即时粘贴（终端中用 `Ctrl+V` / `Ctrl+Shift+V`，macOS 上用 `Cmd+V`），粘贴后自动恢复剪贴板原内容。
  - 同时支持**整句提交**（在停顿时提交）和**实时流式输出**（逐词增量显示，通过 `BackSpace` 差分修正）。
- **系统托盘与全局快捷键**：TinyASR 可安静地驻留托盘，从托盘菜单切换麦克风或模型；在任何应用中都能用快捷键开启/关闭听写（X11/Windows/macOS 上为 `Ctrl+Shift+Space`；Wayland 上由合成器绑定 `tinyasr-gui --toggle`）。

---

## Wayland 全局快捷键与 CLI 控制

在 Wayland 上，合成器在设计上会阻止 X11 全局按键抓取（`XGrabKey`），因此 Wayland 原生窗口内无法像 X11 那样抓取快捷键。TinyASR Studio 运行一个单实例 IPC 套接字（`$XDG_RUNTIME_DIR/tinyasr-gui.sock`，权限 `0600`；Windows 上为命名管道），你可以直接在合成器或桌面快捷键设置中绑定 `tinyasr-gui --toggle`：

- **Hyprland**（`~/.config/hypr/hyprland.conf`）：
  ```ini
  bind = , F9, exec, tinyasr-gui --toggle
  ```
- **niri**（`~/.config/niri/config.kdl`）：
  ```kdl
  F9 { spawn "tinyasr-gui" "--toggle"; }
  ```
- **Sway**（`~/.config/sway/config`）：
  ```ini
  bindsym F9 exec tinyasr-gui --toggle
  ```
- **GNOME / KDE Plasma**：在设置中添加自定义键盘快捷键，命令为 `tinyasr-gui --toggle`。

可用的 CLI 命令：`tinyasr-gui --toggle`（`-t`）、`--start`、`--stop`、`--status`（供 Waybar 等状态栏使用）、`--show`、`--quit`、`--help`、`--version`。

---

## 系统依赖（Linux）

- **Arch Linux / Manjaro**：
  ```bash
  sudo pacman -S webkit2gtk-4.1 gtk3 libayatana-appindicator alsa-lib openssl pkgconf
  ```
- **Ubuntu / Debian（24.04+）**：
  ```bash
  sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev libasound2-dev libssl-dev pkg-config build-essential
  ```
- **Fedora**：
  ```bash
  sudo dnf install webkit2gtk4.1-devel gtk3-devel libayatana-appindicator-gtk3-devel alsa-lib-devel openssl-devel pkgconf-pkg-config
  ```
- *Wayland 原生可选*：安装 `wtype`，可在 XWayland/剪贴板模式之外直接通过 Wayland 虚拟键盘注入文本。

---

## 构建与测试

```bash
git clone https://github.com/Hr-ArshA/tinyasr-gui.git
cd tinyasr-gui

# 开发模式运行
cargo run

# 运行单元测试与 lint
cargo test
cargo clippy --all-targets -- -D warnings

# 构建优化后的 release 二进制
cargo build --release
./target/release/tinyasr-gui
```

---

## 设置与数据位置

配置保存在 `~/.config/tinyasr-gui/settings.json`，下载的模型默认存放在 `~/.local/share/tinyasr-gui/models/`。

---

## 持续集成与发布

- [`.github/workflows/ci.yml`](.github/workflows/ci.yml)：在 Linux（`xvfb`）、Windows 和 macOS 上，对 push 和 pull request 执行 `rustfmt`、`clippy` 和 `cargo test`。
- [`.github/workflows/release.yml`](.github/workflows/release.yml)：在 `v*` 标签或手动触发时构建发布产物——Linux（`x86_64` 与 `aarch64` 的 `.tar.gz` + `.deb`）、Windows（`x86_64` 的 `.zip`）、macOS（`aarch64` 与 `x86_64` 的 `.app` / `.dmg` / `.tar.gz`）。

---

## 致谢与许可

- **GUI 应用作者**：[Hr-ArshA](https://github.com/Hr-ArshA)
- **语音识别引擎与模型**：[dkaraush/tinyasr](https://github.com/dkaraush/tinyasr)

基于 **[GNU GPL v3.0 或更新版本（GPL-3.0-or-later）](LICENSE)** 授权。
