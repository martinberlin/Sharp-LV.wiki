### Atmel driver chip is the mXT144U

[mXT144U Datasheet](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/mXT144U%20Touchscreen%20Controller%20Product%20Datasheet.pdf)

![Touch pinout](https://github.com/martinberlin/Sharp-LV/raw/main/research-documents/MOLEX-502426-TOUCH_Pinout.png)

The 8 pin connector in the PCB corresponding LCSC component is: **C563931**
![PCB Schematic](https://github.com/martinberlin/Sharp-LV/assets/2692928/2148b1f5-6b2e-455b-989a-062f8b4f4975)

After a search online didn't found any open source library for mXT144U. I guess it will be faster to code it than to struggle searching. 
But there is a [Linux driver](https://ww1.microchip.com/downloads/aemDocuments/documents/HMID/ApplicationNotes/ApplicationNotes/AN3084_Using_the_maXTouch_Linux_Driver.pdf) in the Microchip page that can be useful to check I2C calls.-