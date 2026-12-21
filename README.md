# Cardputer ADV — MicroPython IDE (English)

全英文界面的 MicroPython IDE 固件，跑在 **M5Stack Cardputer ADV**（ESP32-S3FN8 / 8 MB Flash / 无 PSRAM / 240×135 屏）上。

This repo contains the **source layer** (board definition + C user modules + application) and a **GitHub Actions pipeline** that builds the complete firmware in the cloud — no local toolchain required.

## 功能 / Features

- 英文编辑器、文件浏览器、问题面板、命令面板、REPL（Attach REPL）
- 纯英文 UI，**不含中文输入法、词库、CJK 字库、背单词**
- 中文等非 ASCII 字符显示为 `?`
- 冻结进固件的 Python 模块，开机即用

## 仓库结构 / Layout

```
boards/M5STACK_CARDPUTER_ADV_EN/   # 板级定义：分区表、sdkconfig、frozen manifest、modules
application/python_en/             # 同上 Python 源码的可读副本
usermods/allmods/                  # USER_C_MODULES 入口（st7789_mpy + nekoedit）
usermods/st7789_mpy/               # 高速 SPI 屏驱动
usermods/nekoedit/                 # C 加速的编辑器绘制
build_en.sh                        # 本地编译脚本（需要本机 IDF）
.github/workflows/build.yml        # 云端编译流水线
```

## 云端编译 / Build in the cloud

1. Fork 或直接使用本仓库
2. 打开 **Actions → build-cardputer-adv-firmware → Run workflow**
3. 约 10~20 分钟后在 **Releases**（tag `firmware-latest`）或该次运行的 Artifacts 里下载：
   - `firmware_merged_0x0.bin` — 整片镜像，烧到 **0x0**
   - `micropython.bin` — 仅应用分区，烧到 **0x10000**

流水线做的事：拉取 MicroPython v1.29.0 → 覆盖本仓库板级定义 → 安装 ESP-IDF v5.4.2 + esp32s3 工具链 → `idf.py build` → `esptool merge_bin` → 发布。

## 本地编译 / Local build

```bash
export IDF_PATH=~/esp/esp-idf        # ESP-IDF v5.4.2
cd micropython/ports/esp32
python "$IDF_PATH/tools/idf.py" -B build_en \
  -D MICROPY_BOARD=M5STACK_CARDPUTER_ADV_EN \
  -D MICROPY_ROM_TEXT_COMPRESSION=OFF \
  -D USER_C_MODULES=<repo>/usermods/allmods/micropython.cmake \
  build
```

## 分区表 / Partition table

| 名称 | 偏移 | 大小 |
|---|---|---|
| nvs | 0x9000 | 16 KB |
| phy_init | 0xF000 | 4 KB |
| factory (app) | 0x10000 | 3 MB |
| vfs | 0x310000 | 4.94 MB |

## 许可 / License

- 应用层与板级定义：MIT
- MicroPython：MIT（https://github.com/micropython/micropython）
- `st7789_mpy`：MIT（https://github.com/russhughes/st7789_mpy）
- ESP-IDF：Apache-2.0

硬件为 M5Stack Cardputer ADV，请遵守 M5Stack 的相关条款。
