
[S3 Hardware PCB](https://github.com/martinberlin/Sharp-LV/tree/main/S3-silicon-Sharp-Touch) and Sharp 400*240 display is fully working. Next steps:

HARDWARE

- Design a 3D-case where is possible to add an optional watch strap holder. This will protect the display so we can make sure not to break it.

SOFTWARE

- Prepare an example where we can read all the I2C connected peripherals such as RTC and IMU.
- Program watch example. It should be able to fetch date and hour from the web but also possible to move the hour forward and backwards in case of summertime
- Add some visual representation of the IMU axis
- Add a small top menu to be able to navigate with the touch over this exampes:  WATCH | IMU | CONFIG
- Make a small Config section where you can control some design aspects like Font or Color of background (Black / White text or the opposite)

### LVGL configuration

The sdkconfig that is in this repository should already work to have a working demo. Is important to know that the LVGL color setting to work correctly with this driver is the following:

→ Component config → LVGL configuration → Color Settings :  Color depth (8: RGB232)

### How to get a display

The seller is called Jason and there has been communication with him. He told us there are approx. 200 units available from a project that was at the end not mass fabricated (BTC wallet)

[SHARP LCD with touch eBay listing](https://www.ebay.com/itm/266440361347)


Sadly we could never get the NRF52to the low consumption state we wanted so the original design never went to fabrication 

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

