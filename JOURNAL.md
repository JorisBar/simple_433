---
title: "Simple 433"
github: "https://github.com/JorisBar/simple_433"
description: "433 MHz transmitter and receiver PCBs with impedance matched wire antennas using a VNA. The PCBs are intended to be manufactured at home using the toner transfer PCB etching method. An emphasis is put on the RF performance of these PCBs."
created_at: "2026-12-29"
total_time: "19h 18m"
---

# December 30, 2026: VNA measurements
<!-- fabricate:entry 8530 -->

## VNA CALIBRATION PCBs

To calibrate my LiteVNA 64 i needed to fabricate some calibration PCBs. I designed them in KiCAD and etched them at home with iron III chloride. The **Short** was made with the SMA connectors being shorted with solder, for the **Load** i used a 0402 49.9R resistor and the **Open** was just the original PCB. I also made one extra PCB for testing conponents.

---

## HOMEMADE INDUCTOR MEASUREMENTS

I wanted to test the feasibility of making my own air-core copper wire incutors, since RF chip inductors are quite expensive and not very available. I used a 3mm drill bit as a guide and used 0.3mm enameled copper wire to maake the inductor. I soldered it to the VNA conponent testing PCB.
Then, I connected the DUT to the VNA and set it to display an inductance in relation to frequency trace. I found the frequencies where the inductance was most stable and took the value from there. The inductor measures at about **67nH**.

---

## 433 MHZ ANTENNA MEASUREMENTS

I have an antenna that i got with a 433MHz RF PCB that i once bought. I wanted to try to measure it in preparation for making my own antennas. The measurements were unexpected. The resonant frequency was **467MHz** and S11 at **433MHz** was **−0.86 dB**. That is really bad. After talking to AI I understood that the antenna didn't have a ground plane and used the coaxial wire extension as it's retutn path. I indend on making ground radials for the antenna next time.

![](https://fabricate.hackclub-assets.com/2d6f1b1536bb5289b0c9f83afc54836d8dadf6cc0b9ef1cef50e2215826543a6/image-jpeg/PXL_20261229_101608462.jpg)
![](https://fabricate.hackclub-assets.com/55ad863ed5b73efe4bb50e5c079e41f26d4273c9cabab439f366a3059f1d6fff/image-jpeg/PXL_20261229_103115152.jpg)
![](https://fabricate.hackclub-assets.com/3bef09f7107c82984078c47e859891a80834b148d3da86f1e5fa6b734ae8d470/image-jpeg/PXL_20261229_104139826.jpg)
![](https://fabricate.hackclub-assets.com/699af45a830e6b81f7ed793da4aa8ad84d415a889deee7bed950347689e78aeb/image-jpeg/PXL_20261229_105037970.jpg)
![](https://fabricate.hackclub-assets.com/db7387845bee91ffeac0afe0a8531bc84e036a04597f44ee8654360e6e4968b9/image-jpeg/PXL_20261230_102549264.jpg)

**Total time spent: 5h**

# December 30, 2026 (entry 2): Wire antenna measurements
<!-- fabricate:entry 8571 -->

## Store-bought helical antenna
I continued testing the helical wire antenna from yesterday. I built wire spokes that act as a ground plane for the antenna. As a result, the measurements were much more stable and I managed to get an accurate reading of the antenna's resonant frequency and S11. However, they didn't match my expectations. The resonant frequency was **460 MHz** instead of the expected **433 MHz**. I tried elevating the setup from the ground to no success. The measurement remained the same.
## Homemade straight wire antenna
I decided to make my own antenna in hopes of reaching the desired resonant frequency. I took 1.5mm2 solid-core copper wire and stripped it. I cut it at 18cm and soldered it to the SMA port. I connected it to the VNA, but as expected the resonant frequency was lower than the target. I kept shortening the antenna with snips until I reached the **433 MHz** resonant frequency. I was suprised by the antenna's performance. The S11 value at **433 MHz** was about **-35dB** (altough it fluctuated quite a bit). 
## Homemade helical wire antenna
After the success with the straight wire antenna I decided to make a more compact helical one. Just in case I cut the wire at **19cm**, but when i measured it, the resonant frequency was already too high at about **540 MHz**. I decided to try again. This time I cut the wire at about **26 cm** (which I though was overkill), but I should have gone a bit longer because now the resonant frequency was at about **438 MHz**. I decided that that is close enough and looked at the S11 values. At the resonant frequency S11 was about **-9dB** which isn't very good (It's alright). I was suprised that changing the shape of the antenna could affect it's performance this much. After talking with AI I learned that the impedance missmatch could be solved with and inductor and a capacitor and the antenna would perform well. I was suprised that it is possible to match the resistive part without using resistors. Looks like I have a lot to learn.

![](https://fabricate.hackclub-assets.com/0bd911b6484ebcd6b1dedc74ab933184716ff2f15afbc3a2c41b8539aaede7e8/image-jpeg/PXL_20261230_111254327.jpg)
![](https://fabricate.hackclub-assets.com/9902e29cfe29a379f66cfc69fb1322f62d3b13a1d87b8e92ba0a854523a52f50/image-jpeg/PXL_20261230_113503048.jpg)
![](https://fabricate.hackclub-assets.com/1277164eb4e10da020d0e6033feb42b2a3f9fdadb57bd4b1ac2081954f67ace9/image-jpeg/PXL_20261230_114943507.jpg)
![](https://fabricate.hackclub-assets.com/429d0c1ee50c2f33aec359a6edc0122c4cb1c52207933ae216fdc53ea3c9d171/image-png/HELICAL1_THICK.png)
![](https://fabricate.hackclub-assets.com/264ca9eef5637e6d0a4bd336170a2fd1c0dae433dc179aee3c3e006b5078c7c9/image-png/HELICAL2_THICK.png)

**Total time spent: 3h 30m**

# December 31, 2026: Designed the receiver PCB
<!-- fabricate:entry 8599 -->

## Components
For the receiver IC i chose the WF480RA. It is a very cheap 433MHz receiver IC that I bought a long time ago from LCSC. I also purchased a crystal for it from LCSC. Additionally I decicded to add a 3.3V LDO so that the PCB could be powered from 5V USB or even higher voltages (up to 24V). All other components are simple passives that I either have from previous orders from LCSC or from Aliexpress. I have a few 0603 wire-wound inductors, but if I'm going to need other values for antenna impedance matching, I'm probably going to make the inductors myself out of enameled copper wire. I also added LEDs for 3.3V and received DATA.
## Schematic
I used the reference schematics of the LDO and the RF IC to choose the majority of components. I used easyeda2kicad to get the symbols and footprints of my LCSC components (this tool is wonderfull). I also added a 5 pin header for Vin, 3.3V, DATA, SHUT, GND. They are breadboard compatible and will enable me to easily prototype and connect MCU dev boards to this PCB.
## PCB layout
I imported all of the components from the schematic and got to work. Because I'm going to be eatching these PCBs myself there are a lot of constraints that I need to take into account. I'm going to try to etch a double sided PCB. The top layer will be for signals and power and the bottom layer will be an uninterrupted ground plane. I will wire-wrapping wire to connect the top layer ground to the bottom layer using DIY vias. It was very interesting to try to design the PCB using only one usable layer, but I managed to do it. I tried to keep the trace going to the antenna as short as possible. As a matter of fact, there isn't really a trace. There are just components one after another. At the end of these components is a throughole pad (that is why in the 3D renders the antenna is just a pin connector). I removed to bottom layer ground plane below the antenna.

![](https://fabricate.hackclub-assets.com/ce848fd14176b35eac94b94c28cbe07b61a0ccc7cfd7e999d64c7c13f43ff62e/image-png/image.png)
![](https://fabricate.hackclub-assets.com/7ae0d53d6051380490bf9f7e30c4bdb5cfa0c9bd8dd89cc1833d3d17c10a63ec/image-png/image.png)
![](https://fabricate.hackclub-assets.com/b947e3f981835942b8c4ffb3c66cc276d0799ed4adbcc264d9d01feac276a54a/image-png/image.png)
![](https://fabricate.hackclub-assets.com/944c0c5594bb8db2dbd5385c42897ca6fe72e8dacacef1ec045eb90d739cb0db/image-png/image.png)

**Total time spent: 4h**

# December 31, 2026 (entry 2): Designed the transmitter PCB
<!-- fabricate:entry 8644 -->

## Components

The main transmitter IC is the **WF4455**. It is also a very cheap **433 MHz** RF IC that I bought from LCSC. It needed a crystal that I did not have, so I ordered one from a local electronics retailer. I also added the same cheap LDO from LCSC that will enable me to use the PCB with power supplies of up to **24V**. All other components are simple 0603 passives. I'm still planning on using homemmade inductors for matching the antenna if the inductors I have won't be enough.
## Schematic

I used the same reference schematic for the LDO and used the reference schematic provided in the datasheet of the WF4455. I also added an LED for 3.3V and a 4 pin header for **VCC, 3.3V, DIN, GND**. I didn't add and LED for DIN, because I thought that it doesn't make as much sense as the DATA LED on the receiver. If you are sending data, you probably already know that and don't need an LED.
## PCB layout

I started off by importing all of my KiCAD settings from the receiver PCB files (my default trace widths and via sizes). Then I started laying out the components. It was a bit easier that the receiver PCB (maybe because i had only one LED or that the RF IC was smaller, altough the crystal was much larger. There are a few places were the traces had to squeeze through (under the sot-23 or near GND vias), but I think that I will be able to manufacture them. As last time, I didn't really have a trace going to the antenna. The RF signal just goes through components without long connections.
## Pin markings on the copper layer

I wanted to add some markings that would let me tell the pins apart and not connect something wrong accidentaly. Because I will be etching these PCBs at home, I won't have a silkscreen layer. I decided to add the pin labels on the top copper layer. It worked out quite well. I also came back to the receiver PCB and did the same.

![](https://fabricate.hackclub-assets.com/00b48b1a4d79d546d6b339cf25f1b9432e5c42d37f103bf988cffc0fd81336d8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/8e99affb2b4ed377704d8aaea5c3170914f6a02fc3a1524fb59e08594da46e23/image-png/image.png)
![](https://fabricate.hackclub-assets.com/a898676a8c9bf830db78a53d0d58e2af59890aa1474087ea8f2482c5b379e18c/image-png/image.png)
![](https://fabricate.hackclub-assets.com/5a7a95e06040d6f00f91110ae25a43d1e68d0337e3623bff448a9fa697dbc8aa/image-png/image.png)

**Total time spent: 2h 48m**

# December 31, 2026 (entry 3): File preperation
<!-- fabricate:entry 8655 -->

## BOM files
To submit my project for review i needed to generate a BOM file, so others can see how much the project costs. It was quite hard to do that because my project includes 2 different PCBs, so they have 2 seperate BOMs. I decided to make individual BOMs for each PCB and a main master BOM for the whole project. First, I filled out the LCSC Part symbol fields in both projects and exported the BOMs. In excel I added the links to the LCSC components. Then, I imported these files into LCSC and got the prices of every component. After that, I combined both PCBs' BOMs to make one master BOM with prices and LCSC links. 
## Schematic and PCB layout files
Then I needed to export my schematics and PCB layouts. This wasn't as easy as I thought. The whole proccess is a bit confusing because there are a lot of different file formats and layers. In the end, I decided to export SVG files of the schematics, top and bottom layers of both PCBs. I also screenshotted the 3D renders of the PCBs and exported the STEP files. 
I can't attach all of the images to this journal entry because SVG is not supported here.

![](https://fabricate.hackclub-assets.com/f6ada0495a9c759eb9ec2d038fcc55f7f21a7c910bd4d06b16bb540c6988ed84/image-png/simple_433_receiver_3D_render.png)
![](https://fabricate.hackclub-assets.com/25c8973bd32ee0f072100a20bcc159a03237583be482488ac46d165183e4e802/image-png/simple_433_transmitter_3D_render.png)

**Total time spent: 2h**

# December 31, 2026 (entry 4): Wrote the README
<!-- fabricate:entry 8659 -->

The last part of this profect is writing the README.md file. I had all of the other files prepared, so i just needed to write the whole text and import all of the images and BOM. This was quite time consuming. I made sure to read all of the hackclub's instructions on writting READMEs and submitting. I think I did a good job. I explained the whole project and my reason for making it. Everything came out looking quite well.

![](https://fabricate.hackclub-assets.com/65b6670d354cb485b6db372d198981e33f2067da8ab90a20977ad7ef62118b1a/image-png/image.png)
![](https://fabricate.hackclub-assets.com/b7ba5a9840861823a4ea5eea041aae0485cc765d41ddc3ecb41d9622e8f9d814/image-png/image.png)

**Total time spent: 2h**
