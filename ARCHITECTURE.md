# Industrial CAN IoT Gateway Architecture

This document describes the `Keil_Variant` firmware. For build, flash and pin assignments, see the [README](README.md).

## System overview

The gateway initiates a read when an operator presses a button. The sensor node samples the LM35 and formats the CAN response. The gateway takes the reading from that response, displays it locally and forwards it over Wi-Fi. Each STM32 communicates with an MCP2515 over SPI. A separate transceiver on each side drives CAN_H and CAN_L.

```mermaid
flowchart TB
    Buttons["SW_UP / SW_DN"] --> Gateway["STM32F401 gateway"]
    Gateway <-->|"SPI2"| GatewayCAN["MCP2515 and transceiver"]
    GatewayCAN <-->|"CAN bus"| NodeCAN["MCP2515 and transceiver"]
    NodeCAN <-->|"SPI1"| Node["STM32G030 sensor node"]
    Sensor["LM35"] -->|"ADC1 channel 0"| Node
    Gateway -->|"4-bit GPIO"| LCD["16×2 LCD"]
    Gateway -->|"USART6"| WiFi["ESP8266"]
    WiFi -->|"HTTP over TCP"| Server["Telemetry server"]
```

## Firmware responsibilities

| Component | Responsibility | Source |
| --- | --- | --- |
| Gateway application | Initializes peripherals, polls buttons and CAN, updates the LCD, and calls the Wi-Fi transport | [Gateway main.c](Can_Gateway/Core/Src/main.c) |
| Sensor application | Reads the active-low DIP address on each loop pass, samples the LM35 on a matching CAN ID, and sends the response | [Node main.c](CAN_NODE/Core/Src/main.c) |
| CAN frame layer | Reads and writes MCP2515 CAN buffers, translates IDs and payloads, and programs controller timing and receive filters | [Gateway CANSPI.c](Can_Gateway/Core/Src/CANSPI.c), [node CANSPI.c](CAN_NODE/Core/Src/CANSPI.c) |
| CAN controller driver | Issues MCP2515 commands over STM32 HAL SPI using a GPIO chip select | [Gateway MCP2515.c](Can_Gateway/Core/Src/MCP2515.c), [node MCP2515.c](CAN_NODE/Core/Src/MCP2515.c) |
| LCD driver | Sends 4-bit commands and characters and defines a custom degree glyph | [16x2_LCD.c](Can_Gateway/Core/Src/16x2_LCD.c) |
| Network transport | Initializes the ESP8266 with AT commands and sends a GET request over TCP | [UART6.c](Can_Gateway/Core/Src/UART6.c) |

## Startup and request flow

**Gateway.** `main()` initializes HAL, the system clock, GPIO, SPI2 and USART6. `Gateway_Init()` initializes the CAN controller, shows the LCD welcome screen and runs `Wifi_Init()`. Button and CAN polling begin once Wi-Fi initialization returns. The loop calls `Task1_CAN_DataFrame()` and `Task2_CAN_ResponseFrame()` in sequence. A received frame triggers the display update, followed by a synchronous call to `Task3_KMserver()`.

**Sensor node.** `main()` initializes HAL, the system clock, GPIO, ADC1 and SPI1, then initializes the CAN controller. The loop calls `Read_Node_ID()` and `Process_CAN_Messages()`. The node starts an ADC conversion after finding a matching frame and waits for the conversion to finish before constructing its response.

```mermaid
sequenceDiagram
    actor Operator
    participant Gateway
    participant Node as Sensor node
    participant ESP as ESP8266
    participant Server as HTTP server
    Operator->>Gateway: Press SW_UP or SW_DN
    Gateway->>Node: Standard CAN data frame, DLC 0
    Note over Node: Match CAN ID to DIP address and sample LM35
    Node-->>Gateway: Same CAN ID, DLC 1, byte 0 = temperature
    Note over Gateway: Update LCD for node 1 or 2
    Gateway->>ESP: Open TCP connection and send GET
    ESP->>Server: Forward request
```

## CAN interface

Both drivers write `CNF1 = 0x00`, `CNF2 = 0xE5` and `CNF3 = 0x83` before entering normal mode. A **16 MHz MCP2515 oscillator** gives **500 kbit/s**. The same settings yield **250 kbit/s** with an 8 MHz oscillator. The STM32-to-MCP2515 SPI interface has its own clock. It runs in SPI mode 0 at 2 MHz on the gateway and 8 MHz on the node. [MCP2515 datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2515-Family-Data-Sheet-DS20001801K.pdf)

| Message | Sender | CAN ID and type | DLC | Payload |
| --- | --- | --- | --- | --- |
| Temperature request | Gateway | `0x001` for SW_UP, `0x002` for SW_DN. Standard 11-bit data frame | 0 | Empty |
| Temperature response | Sensor node | Same numeric ID as the request. Standard 11-bit data frame | 1 | Byte 0 contains unsigned whole °C |

The node derives its address as `(A2 << 2) | (A1 << 1) | A0`, where each value is 1 when the corresponding pin reads low. The DIP inputs can encode 0–7 and the gateway buttons issue requests for IDs 1 and 2. A sample transaction is ID `0x001` with no data, followed by ID `0x001` carrying `0x1B` for 27 °C.

The node currently checks only the received numeric ID. The gateway consumes the first data byte of any frame returned by the driver and calls the upload function. The table describes the intended exchange. Firmware does not validate DLC and ID type at the application layer, match responses to pending requests, or report a response timeout. A held button can send repeated requests after the 200 ms debounce delay.

## Temperature encoding

The node performs a software-triggered, 12-bit ADC conversion on ADC1 channel 0. Its conversion uses an assumed 3.3 V reference and the LM35 scale of 10 mV per °C.

```text
voltage_V = adc_code × 3.3 / 4095
temperature_C = voltage_V × 100
```

The firmware casts the result to `uint8_t`, truncating the fractional part for values in range. The payload represents whole degrees from 0 to 255. It has no signed-temperature, fractional or error encoding. There is no saturation step before the cast.

## ESP8266 and HTTP

The gateway uses blocking STM32 HAL calls on USART6 at **115200 baud, 8N1**, without hardware flow control. The startup path sends `AT`, selects Wi-Fi mode 3, joins the configured network using `AT+CWJAP_DEF`, selects a single connection using `AT+CIPMUX=0`, and selects normal transmission mode using `AT+CIPMODE=0`. The code retries each startup command until its receive buffer contains `OK`.

For a received sample, `Wifi_Transmit()` sends `AT+CIPSTATUS`, issues `AT+CIPSTART` for TCP port 80, and requests transmission with `AT+CIPSEND`. It formats the following request, ending it with `\r\n\r\n`.

```text
GET /page.php?temp=<temperature_c>&hum=29&dev=<node_id>
```

| Query parameter | Value |
| --- | --- |
| `temp` | Decimal temperature from CAN byte 0 |
| `hum` | Literal `29` in the firmware |
| `dev` | Decimal CAN ID as read by the network module |

The gateway uses plain TCP and a bare HTTP request line. Configure the HTTP server separately and make sure it accepts that format.

## Implementation limits

| Area | Behavior in this branch |
| --- | --- |
| Execution | Each target runs a bare-metal polling loop. LCD writes, UART waits and delays occupy the gateway loop. The functions named `Task1`, `Task2` and `Task3` run as ordinary function calls. |
| Startup and faults | Wi-Fi setup can block gateway startup indefinitely while awaiting `OK`. Both targets enter a halt loop if CAN initialization fails. The node also halts when its CAN send call cannot queue the response. |
| Upload status | The LCD displays `UPLOADED TO SERV` for IDs 1 and 2 before the gateway calls the ESP8266 routine. Verify receipt at the server. The UART routine uses fixed byte counts and delays and does not inspect the TCP or HTTP response. |
| Data formatting | The LCD integer-to-string helper and the 16-character upload label both leave their strings unterminated. The gateway defines `nodeID` as `uint32_t`, while `UART6.c` declares it as `uint8_t`. Those declarations need to agree for reliable formatting. |

The `.ioc` files and the checked-in HAL initialization describe the hardware configuration. For changes to CAN addressing, timing or payload encoding, update both firmware projects and this document together.
