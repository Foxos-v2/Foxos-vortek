# Foxos-vortek

Vulkan wrapper on top of the host driver for Winlator.
用于 Winlator 的、建立在宿主驱动之上的 Vulkan 封装层。

Upstream: https://github.com/brunodev85/vortek

## 预构建包

Release：[vortek-packages](https://github.com/Foxos-v2/Foxos-vortek/releases/tag/vortek-packages)

- [vortek.tar.gz](https://github.com/Foxos-v2/Foxos-vortek/releases/download/vortek-packages/vortek.tar.gz)
- 大小：1,872,795 字节
- SHA-256：`5cacdb4137219a449a118d02eb10667f7fd761b6fe5969f5bd830b8e6825fd7d`
- 包内文件：`lib/libvulkan_vortek.so`、`lib/libvortek_bcn_layer.so`、`share/vulkan/**`、`opt/vortek/server/**`

## 使用方法

1. 将 `vortek.tar.gz` 放到：
   `/data/data/com.termux/files/usr/glibc/opt/vortek/vortek.tar.gz`
2. 打开 Wine 菜单，进入“驱动切换”，选择 **Vortek**。
3. 菜单会把压缩包解压到 `glibc/` 根目录，并启动 `glibc/opt/vortek/server/vortekrenderer-cli`。
4. Bionic 驱动复用本包的客户端和宿主；使用 Bionic 前需要本包存在。

说明：本包供 FoxOS glibc Wine 的 Vortek/Bionic 驱动路径使用；Vortek 宿主服务运行在 Termux 侧，使用系统 GPU 驱动。
