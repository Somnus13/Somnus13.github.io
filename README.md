# Cardputer ADV · FC / NES 固件指南

原项目 [engneer-hamachan/area512](https://github.com/engneer-hamachan/area512)

[在线烧录与下载](https://somnus13.github.io/) · adv-fc-gmt028-05 · 2026-12-18

适用于 ESP32-S3、8 MB Flash 的 Cardputer ADV 和 GMT028-05 V1.1 七针 ILI9341 外屏。断电后按接线说明核对供电和引脚。外屏横向 320×240，游戏居中显示，左右各留 32 像素。GPIO13 留空。

## 烧录

先备份设备数据。独立固件会替换应用和分区表，覆盖部分数据区，不支持 OTA 或 Launcher 单应用安装。烧录不会修改 SD 卡。恢复其他固件时请刷回对应的完整镜像。

1. 使用 USB 数据线连接电脑，关闭串口监视器。在桌面 Chrome 或 Edge 打开上方网站，点击在线烧录，选择设备串口，按提示安装。等待完成后重启。
2. 若无法连接，关闭电源，拔下 USB，按住 G0 再接入 USB，松开后重新选端口。
3. 也可下载合并镜像，在下载目录运行下列命令。将 PORT 替换为实际串口，如 COM5 或 /dev/cu.usbmodem101。Windows 可用 py 替换 python3。

```sh
python3 -m pip install esptool==4.5.1
python3 -m esptool --chip esp32s3 --port PORT --baud 115200 write_flash 0x0 adv-fc-gmt028-05-full.bin
```

合并镜像从 0x0 写入一次，包含引导程序、分区表、boot_app0 和应用。源码构建请在解压后的项目根目录执行 `pio run -d firmware/fc -e adv-fc-gmt028-05`，追加 `-t upload` 可直接烧录。

## SD 卡与示例

备份后将 microSD 卡格式化为 FAT32。在根目录创建 roms，再在其中创建 nes。下载 [彩条测试](https://somnus13.github.io/adv-test.nes) 和 [超级玛丽](https://somnus13.github.io/mario.nes)，按以下路径保存，安全弹出后关机插卡。

```text
/roms/nes/adv-test.nes
/roms/nes/mario.nes
```

仅扫描该目录，最多显示 128 个文件。请解压为兼容的 iNES 文件，不支持 ZIP、NES 2.0 或所有 Mapper。建议用简短且唯一的英文文件名。电池存档按文件名保存在 /nes_saves/，不支持即时存档，写入期间请勿断电。

## 开始游戏

- 列表中用 W / S 上下选择，R 重扫，Enter 启动。每次加载都会复制 ROM 到 Flash，请等待完成。
- 先运行 adv-test.nes。外屏应显示黑、红、绿、蓝竖条。按住 J，黑条变白并发声，松开后恢复并静音。
- WASD 控制方向，J 对应 A，K 对应 B，Enter 开始，空格选择。用 - / = 调音量，[ / ] 调内屏亮度。七针屏没有背光控制脚。
- 长按 Go 一秒，尝试保存 SRAM 并重启返回列表。选择 mario.nes，进入标题画面后按 Enter。
- 列表为空时检查卡格式、目录及扩展名。外屏白屏时先断电核对接线、供电和屏幕型号。已完成编译及主机测试，实机兼容性仍需验证。
