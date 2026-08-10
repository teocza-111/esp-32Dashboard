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
- Seeed Studio Xiao ESP32-S3 Plus
- Waveshare 4.2" e-ink display
- 4000mAh li-po
- 2 * 100kOhm Resistors
- JST-BEC female connector
- Male and female pin headers 8x2.54mm
# Firmware
Uploading the firmware is simple enough, open the .ino file in Arduino IDE and upload it into your Esp32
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
|4000mAh li-po battery          |The power source                          |1       |14.20           |https://pl.aliexpress.com/item/1005009212214659.html|AliExpress     |
|Seeed Studio Xiao ESP32-S3 Plus|MCU                                       |1       |14.29           |https://pl.aliexpress.com/item/1005008329745247.html|AliExpress     |
|Waveshare 4.2" e-ink display   |The display                               |1       |35.15           |https://pl.aliexpress.com/item/1005012036132680.html|AliExpress     |
|PCB                            |It's... Well a PCB                        |1       |10.00           |https://jlcpcb.com                                  |JLCPCB         |  
|Male pin headers               |Connecting the display to the pcb         |1       |1.04            |https://pl.aliexpress.com/item/1005012870954370.html|AliExpress     |  
|Female pin headers             |Connecting the display to the pcb         |1       |3.55            |https://pl.aliexpress.com/item/1005003610333849.html|AliExpress     |
|TOTAL                          |COST IN USD                               |        |78.23           |                                                    |               |
