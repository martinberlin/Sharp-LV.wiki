### nrf52840 Microcontroller we plan to use

![nrf52840_qiaa_var1_schematic](https://github.com/martinberlin/Sharp-LV/assets/2692928/e21313f6-5bd7-4982-b6f3-d8c73ccf71e7)

**Arduino pin mapping reference**

```C
// SPI in pins_arduino.h
#define PIN_SPI_MISO  (12u)
#define PIN_SPI_MOSI  (11u)
#define PIN_SPI_SCK   (13u)
#define PIN_SPI_SS    (10u)

// Other mappings
// D8 - D13
  { P0_21, NULL, NULL, NULL },     // D8
  { P0_27, NULL, NULL, NULL },     // D9
  { P1_2,  NULL, NULL, NULL },     // D10
  { P1_1,  NULL, NULL, NULL },     // D11/MOSI
  { P1_8,  NULL, NULL, NULL },     // D12/MISO
  { P0_13, NULL, NULL, NULL },     // D13/SCK/LED
// D0 - D7
  { P1_3,  NULL, NULL, NULL },     // D0/TX
  { P1_10, NULL, NULL, NULL },     // D1/RX
  { P1_11, NULL, NULL, NULL },     // D2
  { P1_12, NULL, NULL, NULL },     // D3
  { P1_15, NULL, NULL, NULL },     // D4
  { P1_13, NULL, NULL, NULL },     // D5
  { P1_14, NULL, NULL, NULL },     // D6
  { P0_23, NULL, NULL, NULL },     // D7
```

### Target board to test this

https://wiki.seeedstudio.com/XIAO_BLE/

Pinout:
![nRF52 Seeed pinout](https://files.seeedstudio.com/wiki/XIAO-BLE/pinout2.png)

