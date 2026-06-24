# Overview
An esp-32 based dashboard with a 4.2" e-ink display from waveshare.
## Why?
Its main purpouse is just sitting on a desk and looking nice, nothing much besides that.
## Features
- Displaying current spotify playing song
- Time and date
- Weather
- [WIP]
# Part List
- [Seeed Studio Xiao ESP32-S3 Plus](https://kamami.pl/xiao/1195704-xiao-esp32s3-plus-plytka-rozwojowa-z-mikrokontrolerem-esp32s3-5906623496303.html)
- [Waveshare 4.2" e-ink display](https://botland.com.pl/wyswietlacze-e-paper/9655-e-paper-e-ink-42-400x300px-modul-z-wyswietlaczem-spi-waveshare-13353-5904422338312.html)
- [4000mAh li-po](https://pl.aliexpress.com/item/1005009203240917.htm)
- 2 * 100kOhm Resistors -- i already own them
- JST-BEC female connector
- Male pin headers 8x2.54mm -- They come with the display
# Media
## Schematics & PCB
![sch](https://github.com/teocza-111/esp-32Dashboard/blob/main/Media/schematic.png)
![PCB](https://github.com/teocza-111/esp-32Dashboard/blob/main/Media/PCB.png)
## Renders
![PCB](https://github.com/teocza-111/esp-32Dashboard/blob/main/Media/PCB-render.png)
![V0](https://github.com/teocza-111/esp-32Dashboard/blob/main/Media/dashboard-render-nocase.png)
![assembly](https://github.com/teocza-111/esp-32Dashboard/blob/main/Media/V1assembly.png)
## Bill of materials
|Name                           |Purpose                                   |Quantity|Total Cost (USD)|Link                                                |Distributor    |
|-------------------------------|------------------------------------------|--------|----------------|----------------------------------------------------|---------------|
|JST-PH 2.0 Female              |Connecting the battery to the mcu         |1       |0.00            |N/A                                                 |Me             |
|100kOhm Resistors              |Safely reading the volatage of the battery|2       |0.00            |N/A                                                 |My resistor kit|
|4000mAh li-po battery          |The power source                          |1       |15.61           |https://pl.aliexpress.com/item/1005009889665207.html|AliExpress     |
|Seeed Studio Xiao ESP32-S3 Plus|MCU                                       |1       |13.23           |https://pl.aliexpress.com/item/1005008329745247.html|AliExpress     |
|Waveshare 4.2" e-ink display   |The display                               |1       |34.76           |https://pl.aliexpress.com/item/1005012036132680.html|AliExpress     |
|PCB                            |It's... Well a PCB                        |1       |10.00           |https://jlcpcb.com                                  |JLCPCB         |       
