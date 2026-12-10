# Industrial CAN IoT Gateway

This Keil MDK-ARM branch contains two STM32 firmware projects. A gateway button requests a temperature reading from a CAN sensor node. The node samples an LM35 and returns the reading. The gateway displays it on a 16×2 character LCD and attempts to forward it to an HTTP endpoint through an ESP8266.

## Projects

| Firmware | Microcontroller | Open in Keil µVision |
| --- | --- | --- |
| Gateway | STM32F401RBT6 (Cortex-M4) | [CAN-IOT-GATEWAY.uvprojx](Can_Gateway/MDK-ARM/CAN-IOT-GATEWAY.uvprojx) |
| Sensor node | STM32G030F6P6 (Cortex-M0+) | [CAN_IOT_NODE0.uvprojx](CAN_NODE/MDK-ARM/CAN_IOT_NODE0.uvprojx) |

Each project keeps application and peripheral code under `Core/`, STM32 HAL and device files under `Drivers/`, and the Keil project and startup assembly under `MDK-ARM/`. The CubeMX files record each target's pin, clock and peripheral configuration. [Gateway .ioc](Can_Gateway/CAN-IOT-GATEWAY.ioc) · [Node .ioc](CAN_NODE/CAN_IOT_NODE0.ioc)

For the firmware flow, CAN frame format and HTTP request, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Hardware and wiring

Use one gateway board, at least one sensor board with an LM35, and one MCP2515 with a CAN transceiver per board. The gateway also uses an ESP8266 running compatible AT firmware, a parallel 16×2 LCD and two push buttons. Use an ST-LINK probe or the board's onboard ST-LINK for programming over SWD.

Connect the transceivers to the same CAN_H/CAN_L pair and share the signal ground. Use 120 Ω termination at each physical end of the bus, accounting for any terminators already fitted to the modules. Both CAN drivers target 500 kbit/s with a 16 MHz MCP2515 oscillator. Check the oscillator on each module before bring-up. Verify power and logic levels against the board and module documentation.

### Gateway pins

| Interface | STM32 pins | Connection |
| --- | --- | --- |
| MCP2515 on SPI2 | PB10 SCK, PC2 MISO, PC3 MOSI, PC4 CS | Chip select is active low |
| ESP8266 on USART6 | PC6 TX, PC7 RX | PC6 → ESP RX, PC7 ← ESP TX. 115200 baud, 8N1, no flow control |
| LCD data | PB0 D4, PB1 D5, PB2 D6, PB3 D7 | 4-bit parallel data |
| LCD control | PB4 RS, PB5 R/W, PB8 EN | Firmware drives R/W low for writes |
| Node-select buttons | PC8 SW_UP, PC9 SW_DN | Internal pull-ups, active low |
| SWD | PA13 SWDIO, PA14 SWCLK | Connect ST-LINK and ground |

### Sensor node pins

| Interface | STM32 pins | Connection |
| --- | --- | --- |
| MCP2515 on SPI1 | PA1 SCK, PA6 MISO, PA7 MOSI, PA4 CS | Chip select is active low |
| LM35 output | PA0 | ADC1 channel 0 |
| Node address | PA5 A0, PA11 A1, PA12 A2 | A0 is the least significant bit. Internal pull-ups make a grounded input read as 1 |
| SWD | PA13 SWDIO, PA14 SWCLK | Connect ST-LINK and ground |

The STM32G030F6 TSSOP20 pinout labels PA11 and PA12 as `PA11 [PA9]` and `PA12 [PA10]`. Match those labels to the board schematic when wiring the DIP switches. [STM32G030 datasheet](https://www.st.com/resource/en/datasheet/stm32g030f6.pdf)

## Build and flash

1. Clone the Keil branch.

   ```bash
   git clone --branch Keil_Variant --single-branch https://github.com/raayanmini/Industrial-CAN-IoT-Gateway.git
   cd Industrial-CAN-IoT-Gateway
   ```

2. Install Keil MDK with µVision on Windows and register an Arm Compiler 5 toolchain. Both project files record **Arm Compiler 5.06 update 1, build 61**. Through Pack Installer, select the device packs and CMSIS version recorded in the projects. [Keil STM32F4xx_DFP 2.17.1](https://kmserver.kernelmasters.com/keil/02-Keil.STM32F4xx_DFP.2.17.1.pack) · [Keil STM32G0xx_DFP 1.2.0](https://kmserver.kernelmasters.com/keil/Optional_CAN-Keil.STM32G0xx_DFP.1.2.0.pack) · [Keil](https://kmserver.kernelmasters.com/keil)
3. Open each `.uvprojx` in µVision. If the node build reports a missing `core_cm0plus.h`, check **Project → Manage → Run-Time Environment → CMSIS → CORE** and verify that the active configuration exposes the CMSIS Core include directory. The node checkout contains STM32G0 device headers and relies on the pack for the core headers. [µVision project and pack options](https://www.keil.com/support/man/docs/uv4/uv4_ui_manage.asp)
4. Review the lab Wi-Fi settings in `Connect_Wifi_Cmd()` and the TCP endpoint in `Wifi_Transmit()` before building the gateway. Use a test network and a server you control that accepts the documented request. Changing credentials, host or request formatting also requires reviewing the fixed UART transmit lengths. Keep real credentials out of commits. [UART6.c](Can_Gateway/Core/Src/UART6.c) · [HTTP request format](ARCHITECTURE.md#esp8266-and-http)
5. Select **Project → Rebuild all target files** for each project. The projects enable HEX output under `Can_Gateway/MDK-ARM/CAN-IOT-GATEWAY/` and `CAN_NODE/MDK-ARM/CAN_IOT_NODE0/`, respectively.
6. Connect ST-LINK to the corresponding board. In **Options for Target → Debug**, select ST-LINK and SWD. In the debugger settings under **Flash Download**, verify the programming algorithm for the selected STM32 device. Use **Flash → Download** and reset the board to run the firmware.

## Run the demo

1. Set the node address with the DIP switches. For node 1, ground A0 and leave A1/A2 high. For node 2, ground A1 and leave A0/A2 high. Give each installed node a unique address.
2. Power the node and gateway. Wait for the gateway LCD to reach `SELECT ANY NODE?` after Wi-Fi initialization.
3. Press **SW_UP** for node 1 or **SW_DN** for node 2. The expected response is a one-byte temperature in whole °C. The gateway attempts to display the node and temperature and send the reading to the configured server.
4. To verify the exchange, capture CAN traffic at the configured bit rate. Look for a standard frame with ID `0x001` or `0x002` and DLC 0, followed by a frame with the same ID and DLC 1. Verify delivery separately in the receiving server's log. The LCD upload message appears before the HTTP attempt and provides no server acknowledgement.

| Symptom | First check |
| --- | --- |
| LCD stays on Wi-Fi initialization | Confirm ESP8266 power, crossed TX/RX, UART settings and AT firmware compatibility. The gateway retries its startup commands while it waits for `OK`. |
| CAN request appears without a response | Check the node DIP setting, transceiver wiring, bus termination and MCP2515 oscillator. Verify the node received the request before troubleshooting the ADC. |
| CAN response arrives but the server receives nothing | Observe the ESP8266 UART exchange and confirm the configured endpoint, byte counts and server log. |
| CAN data is correct but the LCD prints extra characters | Check the LCD wiring and the gateway's integer-to-string helper. It currently leaves the output unterminated. |

## Credits and license

The firmware headers credit Moola Srikanth Reddy, Maram Amulya, Tandra Vasantha Likitha, K Lavanya, Nagireddy Sai Krishna and K Sathwik.

The repository includes the GNU GPL v3 license text. See the individual vendor notices in the HAL, CMSIS and MCP2515 sources for their terms. [LICENSE](LICENSE)
