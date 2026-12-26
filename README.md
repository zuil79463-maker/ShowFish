# Showfish · 单鱼展示与鱼缸

ESP32-C3、4 MB Flash、ESP-IDF 5.3.6、ILI9488 横屏 480 × 320。依次展示蓝吊鱼、小丑鱼、黄吊鱼、水母、绿吊鱼、斑马异型、斗鱼、飞角鱼、海龟、海马、金鱼、狮子鱼、蝶鱼，均为普通。每页一条，24 秒自转一圈。

模型由 `tools/models.py` 生成。名称位图保存在 `main/fish/catalog.dat`，可在安装 Pillow 和微软雅黑的 Windows 上执行 `python tools/catalog.py` 重新生成。运行下方电脑预览脚本后，可在本地打开 `build-host/catalog.png` 查看全部 13 种模型。


## 操作

- 上电静置 2 秒建立体感基准。左右倾斜超过 5° 时改变观察角度，倾斜越大转得越快。没有传感器时保留自动旋转和触摸。
- 首次轻点屏幕后松开，依次按住左上、右上、右下、左下、中心的白十字约 0.2 秒并松开。校准结果保存到 NVS，每点等待 15 秒超时后回到展示，轻点可重试。
- 按住暂停自转，左右拖动 240 像素转半圈。松手或恢复水平 5 秒后继续自转。触摸优先。
- 轻点最左或最右 60 像素切换上一条或下一条，循环翻页。点击应短于 350 毫秒，移动小于 12 像素。

## 鱼缸

- 完成触摸校准后，向上划至少 80 像素并松开进入鱼缸。向下划退出，恢复之前的单鱼和角度。竖直位移需超过水平位移的 1.5 倍。
- 13 只生物在 960×640 的黑色空间中独立游动。初始视窗为中央 480×320，屏幕外的生物继续游动。退出后暂停，再进入时保留位置。
- 左右、前后倾斜可平移视窗，支持斜向移动。相对静置基准 4° 内停止，每轴 30° 时达到 240 像素/秒。断连时视窗停止，重新识别后保持静止 2 秒。上下方向相反时在 Showfish 菜单切换 SHOWFISH_INVERT_PITCH。
- 电脑预览脚本测试 30 分钟模拟游动，并在本地 `build-host/` 目录生成视窗图 `aquarium.png` 和完整鱼缸图 `aquarium-world.png`。实际帧率需从设备日志核实。

## 接线与配置

| 信号 | GPIO |
|---|---|
| LCD SCK / MOSI / CS / RESET / DC | 6 / 7 / 10 / 20 / 21 |
| XPT2046 CLK / DIN / DO / CS | 6 / 7 / 5 / 3 |
| SD CS | 4，保持高电平 |
| I²C SDA / SCL | 0 / 1 |

LCD SDO 和触摸 IRQ 悬空。姿态模块 AD0 接 3.3V，地址 0x69，支持 MPU6050 和 MPU6500。0x68 留给 DS3231。若传感器未响应，程序每 5 秒重试。USB Serial/JTAG 用于下载和串口日志。

在 ESP-IDF 终端运行以下命令，端口按实际设备选择。首次刷入需包含引导程序和分区表，工程使用 3 MiB 单应用分区。

```powershell
idf.py set-target esp32c3
idf.py build
idf.py -p COM11 flash monitor
```

本机也可运行 `powershell -ExecutionPolicy Bypass -File tools/build.ps1` 编译。通过 `idf.py menuconfig` 的 Showfish 菜单可调整 LCD 的 SPI 时钟（初始化 10 MHz，刷屏默认 40 MHz，花屏可退回 20 MHz）、体感轴向和反向，或开启 LCD 色彩和方向测试。测试模式循环显示色块，关闭后重新编译恢复鱼类展示。

## 电脑预览与测试

```powershell
powershell -ExecutionPolicy Bypass -File tools/preview.ps1
.\build-host\Showfish.exe
```

需要 MinGW GCC 和 Python 标准库。鼠标按住上下拖动模拟划屏，四个方向键模拟倾斜，Esc 退出。脚本运行交互、传感器模拟、逐度旋转和残影测试，并生成 `build-host/angles.png`。每行依次展示 0°、45°、90°、135°、180°、270°。

`tools/models.py` 在构建时生成三维网格、RGB565 纹理和正弦表。电脑与固件共用 C 渲染器和控制逻辑。渲染器按 12 行分块计算深度，合并前后帧覆盖区域，交替使用两个 RGB 缓冲区发送到屏幕。

## 验证记录（实机日志来自原三鱼版本）

- 原固件的完整 4 MiB 备份已校验，保存在本地 `backup/` 目录，可能含设备数据，请勿上传。
- `build-host/board.log` 记录了启用 MPU6500 兼容前的自动旋转测试。1803.032 秒内完成 36721 帧，平均 20.37 FPS，最大单帧耗时 43 ms，空闲堆保持 241744 字节。
- `build-host/imu.log` 记录了兼容更新后的启动、传感器识别和静置校准。实物触摸手感和倾斜方向仍需在屏幕前确认。
- `build-host/display.log` 记录了屏幕引脚初始化修正后的启动。GPIO20 和 GPIO21 复用 UART0，需使用 `gpio_config()` 选择 GPIO 功能。LCD 的 SDO 未连接，串口帧率只能反映发送进度，不能确认面板实际显示。
- 电脑端覆盖 13 个模型各 360 个角度。在 ESP-IDF 终端执行 `idf.py -DSHOWFISH_CHECK_MODELS=ON build` 可编译开机测试版，改为 OFF 编译正常版。


