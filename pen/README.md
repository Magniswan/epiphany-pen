# 词典笔移植开发

词典笔分支在 GNOME Web 43.1 源码树中直接维护改动。2026-12-12 的 0.1.49 版加入中文小屏菜单、原生数据管理、页内查找、无痕窗口和手机网站选项。版本号对应 Denial 桌面发布。移植代码按 GPL-3.0-or-later 发布，全文见 [COPYING](../COPYING)。上游组件、Wayland 协议和其他第三方材料沿用各自版权和许可。

## 获取与比较上游

```sh
git clone -b pen https://github.com/Magniswan/epiphany-pen.git
cd epiphany-pen
git remote add upstream https://gitlab.gnome.org/GNOME/epiphany.git
git fetch upstream main refs/tags/43.1:refs/tags/43.1
git diff --stat 43.1..pen
```

本分支保留 GTK 3、libhandy、WebKitGTK 4.1 和 Orange EGL 适配。升级大版本前先在独立分支核对 GTK、WebKit API 和依赖版本。

## 快速测试

在 Linux 上使用 Flutter 3.47.9 和 Dart 3.13.7。仓库根目录下执行

```sh
sh pen/test-epiphany-renderer.sh
(cd pen && flutter pub get --enforce-lockfile && dart analyze lib test && flutter test --no-pub)
```

## 构建 ARM64 分包

构建主机需要 Bash、Python 3、Meson、Ninja、Clang、LLD、LLVM 18、pkg-config、dpkg-deb、wayland-scanner、Wayland 和 GBM 开发头文件。为 Linux ARM64 准备与 Denial 匹配的交叉 sysroot、Flutter Linux GTK 引擎及可在构建机执行的 ARM64 目标 gen_snapshot。Flutter 依赖应先按上面的命令缓存。

- 按 [inputs.sha256](inputs.sha256) 准备 Debian ARM64 和 all 包，放入 `EPIPHANY_INPUTS`。可通过 [Debian Snapshot](https://snapshot.debian.org/) 查找指定版本。构建脚本校验文件并将开发包展开到专用、可写的 `PEN_SYSROOT`。
- `PEN_MALI_LIBS` 指向匹配固件的 Mali 库目录，`PEN_PORT_CC` 是目标工具链的 GCC 路径，`PEN_WAYLAND_LIB` 是目标 `libwayland-client.so.0` 的路径。厂商驱动和交叉工具链需单独准备。
- `EPIPHANY_RELEASE_TREE` 为已解包并还原共享链接的 Denial 发布树，需要 Flutter GTK 3.47.9、WebKitGTK 4.1、Linux ARM64 公共库和桌面运行时。[分包与安装说明](https://github.com/Magniswan/denial-port/blob/v0.1.49/docs/device-releases.md)。

配置好上述变量及 `FLUTTER_ROOT` 后，在 Linux 文件系统内构建。输出目录应为新路径。

```sh
export EPIPHANY_BUILD="$HOME/pen-build/epiphany"
export EPIPHANY_INPUTS="$PWD/build/epiphany-inputs"
bash pen/build-epiphany.sh
bash pen/stage-epiphany.sh "$EPIPHANY_BUILD/part"
```

构建直接读取仓库中的 GNOME Web 源码与 `src/pen-*`，无需另外应用补丁。输出中的 `part.json` 和 `tree/` 可供 Denial 的 `tools/compose-release.py` 使用。图形桥只放在浏览器私有目录。QEMU 软件渲染可检查导航与下载，实际 Mali、触控、输入法和媒体播放需要在设备验证。
