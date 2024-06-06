### Atmel driver chip is the mXT144U

[mXT144U Datasheet](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/mXT144U%20Touchscreen%20Controller%20Product%20Datasheet.pdf)

Fact's I've checked so far: After powering pin 1 VDD with 3.3V also DVVD (pin 8) also get's this voltage. 
VddIO in the Datasheet stands for **Digital supply voltage**.
This does not corresponds with the Datasheet PDF of the seller which states that the pin should have 1.8V but also with this power sequence, which if I see right powers VDDIO after VDD:
**VddIO Enabled after Vdd**
The power-up sequence that can be used in applications where VddIO must be powered up after Vdd, is shown in
Figure 5-1.
![mXT144U power-up sequence](https://github.com/martinberlin/Sharp-LV/assets/2692928/46db1259-405b-4595-90c3-93dfcb0a7f78)
Pinout in the Flex PCB:
![Touch pinout](https://github.com/martinberlin/Sharp-LV/raw/main/research-documents/MOLEX-502426-TOUCH_Pinout.png)

The 8 pin connector in the PCB corresponding LCSC component is: **C563931**
![PCB Schematic](https://github.com/martinberlin/Sharp-LV/assets/2692928/2148b1f5-6b2e-455b-989a-062f8b4f4975)

After a search online didn't found any open source library for mXT144U. I guess it will be faster to code it than to struggle searching. 
But there is a [Linux driver](https://ww1.microchip.com/downloads/aemDocuments/documents/HMID/ApplicationNotes/ApplicationNotes/AN3084_Using_the_maXTouch_Linux_Driver.pdf) in the Microchip page that can be useful to check I2C calls.

### I2C Driver – atmel_mxt_ts.c

Following information read in the Linux driver PDF from the touch:
The Linux mainline kernel contains a driver for maXTouch chips that use I2C-based communication. 
The driver was originally added in kernel version 2.6.36 and was called qt602240. It was later renamed to
atmel_mxt_ts in version 2.6.39 onwards.
The atmel_mxt_ts driver is still present in the current v4.19 mainline Linux kernel
https://github.com/torvalds/linux/blob/master/drivers/input/touchscreen/atmel_mxt_ts.c#L834 In that C code I can see how they access the I2C coordinates.

### Inspiration sources

https://github.com/petejohanson/maxtouch-zephyr-module/tree/main/drivers/input Very good Zephyr driver

 The **Zephyr** Project strives to deliver the best-in-class RTOS for connected resource-constrained devices, built to be secure and safe.

[Happiness library](https://gitlab.inria.fr/Loki/happiness/libhappiness/) A library that won't certainly make you happy but has another Michochip Capacitive sensors code examples