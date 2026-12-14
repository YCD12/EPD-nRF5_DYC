# EPD-nRF5

> [!IMPORTANT]
> **本项目已停止更新。** `0x21` 及后续版本的软件开发已迁移至 [YCD12/nRF_EPD](https://github.com/YCD12/nRF_EPD)。
>
> 使用 `0x21` 版固件时，请通过 [nRF_EPD 网页上位机](https://ycd12.github.io/nRF_EPD/html/index.html) 控制设备。

## 项目说明

本项目基于 [tsl0922/EPD-nRF5](https://tsl0922.github.io/EPD-nRF5) 修改，主要适配盒马 4.2 寸价签。

电子墨水屏固件配有[旧版网页上位机](https://ycd12.github.io/EPD-nRF5_DYC/)，可以通过蓝牙传输图像到墨水屏，也可以把墨水屏设置为日历模式（支持农历、节气、节假日调休显示）。

支持的主控芯片有：  `nrf52811` / `nrf52810`，支持的墨水屏驱动有：`UC8176` / `UC8276` / `SSD1619` / `SSD1683` / `JD79668`（黑白/三色/四色墨水屏），同时还支持自定义墨水屏到 MCU 的引脚映射，支持睡眠唤醒（NFC / 无线充电器），支持蓝牙 OTA 固件升级。

![](docs/images/1.jpg)

## 支持设备

- 盒马 4.2 寸价签，黑白红三色版本

    ```
    MCU：nrf52811
    RAM：24K
    ROM：192K

    驱动：UC8176 (EPD_4in2b_V2)
    屏幕引脚：0A0B0C0D0E0F10
    线圈引脚：09
    LED引脚：03/04/05 （有三个 LED，任选一个使用）
    ```

- 其它基于 `nrf51822` / `nrf51802` / `nrf52811` / `nrf52810` 的价签，理论上都支持

## 上位机

可在手机或电脑上通过浏览器的蓝牙接口控制设备。请根据固件版本选择上位机。

- `0x21` 版本请使用 [nRF_EPD 网页上位机](https://ycd12.github.io/nRF_EPD/html/index.html)。
- 旧版固件可使用[本项目的网页上位机](https://ycd12.github.io/EPD-nRF5_DYC/)，也可在本地直接打开本仓库的 `html/index.html`。

- 演示：https://www.bilibili.com/video/BV1KWAVe1EKs
- 交流群: [389017618](https://qm.qq.com/q/SckzhfDxuu) (点击链接加入群聊)

![](docs/images/0.jpg)

上位机支持多种图片抖动算法，且可以对图片进行涂鸦、添加文字。除了显示图片作为电子相框外，还可以切换到日历模式，显示月历、农历节气、节假日、放假调休等信息。

## 致谢

- [tsl0922/EPD-nRF5](https://tsl0922.github.io/EPD-nRF5)
- [ZinggJM/GxEPD2](https://github.com/ZinggJM/GxEPD2)
- [waveshareteam/e-Paper](https://github.com/waveshareteam/e-Paper)
- [atc1441/ATC_TLSR_Paper](https://github.com/atc1441/ATC_TLSR_Paper)
