# Supported Boards

**Total supported boards: 10**

## 1. WeActStudio STM32H723 Core Board
![WeActStudio STM32H723 Core Board](pic/WeActStudio%20STM32H723%20Core%20Board.jpeg)
- URL: https://github.com/WeActStudio/WeActStudio.MiniSTM32H723
- Supported example: `camera_to_lvgl`
- source code: https://github.com/HenryXin/zephyr/tree/add_stm32h723_core_board

## 2. ST STEVAL-STWINKT1B Sensor Development Kit
![ST STEVAL-STWINKT1B Sensor Development Kit](pic/ST%20STEVAL-STWINKT1B%20Sensor%20Development%20Kit.png)
- URL: https://www.arrow.com/en/products/steval-stwinkt1b/stmicroelectronics.html
- Supported example: `sensors`
- source code: https://github.com/HenryXin/zephyr/tree/add-steval-stwinkt1b-board

## 3. FriendlyARM NanoPi NEO
![FriendlyARM NanoPi NEO](pic/FriendlyARM%20NanoPi%20NEO(V1.2).png)
- URL: https://nanopi.io/nanopi-neo.html
- Supported example: `hello_world`
- source code: https://github.com/HenryXin/zephyr/tree/test-nanopi-neo-v1.2

## 4. LILYGO T-Higrow
![LILYGO T-Higrow](pic/LILYGO%20Higrow.png)
- URL: https://lilygo.cc/products/t-higrow
- Supported example: `hello_world`
- source code: https://github.com/HenryXin/zephyr/tree/add_ttgo_t_higrow

## 5. RA2E2 Fast Prototyping Board
![RA2E2 Fast Prototyping Board](pic/RA2E2%20Fast%20Prototyping%20Board.png)
- URL: https://www.renesas.com/en/design-resources/boards-kits/fpb-ra2e2
- Supported example: `hello_world`
- source code: https://github.com/HenryXin/zephyr/tree/add_renesas_ra2e2

## 6. WeAct BluePill-Plus (GD32F303CCT6)
![WeAct BluePill-Plus (GD32F303CCT6)](pic/WeAct%20BluePill-Plus%20(GD32F303CCT6).png)
- URL: https://github.com/WeActStudio/BluePill-Plus
- Supported example: `hello_world`
- source code: https://github.com/HenryXin/zephyr/tree/add_weact_gb32f303cct6_bluepill
- Note the code was based on gd32f403, no gdb32f303 real port exists.

## 7. LilyGo EPD47
- URL: https://github.com/HenryXin/LilyGo-EPD47
- source code: https://github.com/HenryXin/zephyr/tree/add_lilygo_epd47_t5_esp32_wrovere
- Media: [lilygo_epd47_t5_esp32_wrover.mp4](video/lilygo_epd47_t5_esp32_wrover.mp4)

## 8. PROPIX PowerMCU NanoM0-LPC1114
![PROPIX PowerMCU NanoM0-LPC1114](pic/unknown_lpc114devkit.jpeg)
![Hello World on PROPIX PowerMCU NanoM0-LPC1114](pic/unknown_lpc114devkit.png)
- Schematic: PROPIX electronic NanoM0
- Supported example: `hello_world`
- source code: https://github.com/HenryXin/zephyr/tree/add-unknown-lpc1114-devkit

## 9. WeAct Studio AT32F403ACGU7 BlackPill
![WeAct Studio AT32F403ACGU7 BlackPill](pic/WeAct%20Studio%20AT32F403ACGU7%20BlackPill.png)
- URL: https://github.com/WeActStudio/WeActStudio.BlackPill
- Supported example: `hello_world`, `blinky`
- source code: https://github.com/HenryXin/zephyr/tree/add_weact_at32f4_core_board
- Brought up using the Google Antigravity CLI (`agy`) skill (`zephyr-board-bringup-agy`), including native HWMv2 SoC support for Artery AT32F403ACGU7.

## 10. WeActStudio CH32X035CoreBoard
![WeActStudio CH32X035CoreBoard](pic/WeActStudio.CH32X035CoreBoard.png)
- URL: https://github.com/WeActStudio/WeActStudio.CH32X035CoreBoard
- Supported example: `hello_world`
- source code: https://github.com/HenryXin/zephyr/tree/add_weact_ch32x035_coreboard
- Note: the board RX is disconnected to run `hello_world` (power is taken from the RX wire).

## CPU / MCU

| # | Board | MCU / SoC | CPU |
|---|---|---|---|
| 1 | WeActStudio STM32H723 Core Board | STM32H723 | ARM Cortex-M7 |
| 2 | ST STEVAL-STWINKT1B | STM32L4R9 | ARM Cortex-M4 |
| 3 | FriendlyARM NanoPi NEO | Allwinner H3 | ARM Cortex-A7 |
| 4 | LILYGO T-Higrow | ESP32 | Xtensa LX6 |
| 5 | RA2E2 Fast Prototyping Board | R7FA2E2A72DNK | ARM Cortex-M23 |
| 6 | WeAct BluePill-Plus | GD32F303CCT6 | ARM Cortex-M4 |
| 7 | LilyGo EPD47 | ESP32-WROVER-E (ESP32) | Xtensa LX6 |
| 8 | PROPIX NanoM0 | LPC1114 | ARM Cortex-M0 |
| 9 | WeAct AT32F403ACGU7 BlackPill | AT32F403ACGU7 | ARM Cortex-M4 |
| 10 | WeActStudio CH32X035CoreBoard | CH32X035 | RISC-V (WCH QingKe) |
