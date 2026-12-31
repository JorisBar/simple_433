# simple_433
Simple 433 MHz Tx and Rx PCBs with custom matched antennas
<p align="center">
  <strong>Transmitter PCB</strong>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <strong>Receiver PCB</strong>
  <br>
  <img src="PCBs\Transmitter\Images\simple_433_transmitter_3D_render.png" width="48%" alt="Transmitter PCB 3D render">
  <img src="PCBs\Receiver\Images\simple_433_receiver_3D_render.png" width="48%" alt="Receiver PCB 3D render">
</p>


## Why this project?
I recently got a LiteVNA 64 and wanted to start experimenting with antennas. I decided to make this my first project. The frequency is manageable, parts are cheap, and I will have an opportunity to tune an antenna with my VNA.

## Project scope
This project includes two PCBs that will be manufactured at home using the toner transfer method and iron(III) chloride etchant. Additionally, wire antennas will be made from copper wire and tuned with my VNA. The values of the components in the matching networks will be chosen after antenna measurements.

## Project overview

This project includes only the RF PCBs, so separate MCU development boards or other signal sources and receivers are needed. There is also an LED on the receiver PCB, so an MCU is not necessary for very simple signals.

<a href="Media\project_diagram.svg">
  <img src="Media\project_diagram.svg" width="700" alt="Project diagram">
</a>



## Design considerations

| Consideration | Rationale |
| --- | --- |
| **Frequency** | **433 MHz** was chosen because it is easier to work with than 2.4 GHz and components are readily available. |
| **RF ICs** | The **WF4455** and **WF480RA** were chosen because they were the cheapest RF ICs on LCSC. |
| **Fabrication method** | I decided to etch the PCBs myself because JLCPCB shipping takes a long time, and I also wanted to experiment with this method. |
| **PCB stackup** | A **2-layer, 1.5 mm PCB** was chosen because a ground plane is necessary for good RF performance and 2-layer PCBs can be manufactured with DIY etching solutions. |
| **Antenna type** | I chose a **DIY monopole wire antenna** because I wanted to experiment with antenna tuning; a 433 MHz PCB antenna would be too large. |

## Transmitter PCB

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/jorisbar/simple_433/tree/main/PCBs/Transmitter)

<a href="PCBs\Transmitter\Images\simple_433_transmitter.svg">
  <img src="PCBs\Transmitter\Images\simple_433_transmitter.svg" width="700" alt="Transmitter schematic">
</a>

<a href="PCBs\Transmitter\Images\simple_433_transmitter-F_Cu.svg">
  <img src="PCBs\Transmitter\Images\simple_433_transmitter-F_Cu.svg" width="700" alt="Transmitter top layer">
</a>

<a href="PCBs\Transmitter\Images\simple_433_transmitter-B_Cu.svg">
  <img src="PCBs\Transmitter\Images\simple_433_transmitter-B_Cu.svg" width="700" alt="Transmitter bottom layer">
</a>


## Receiver PCB

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/jorisbar/simple_433/tree/main/PCBs/Receiver)

<a href="PCBs\Receiver\Images\simple_433_receiver.svg">
  <img src="PCBs\Receiver\Images\simple_433_receiver.svg" width="700" alt="Receiver schematic">
</a>

<a href="PCBs\Receiver\Images\simple_433_receiver-F_Cu.svg">
  <img src="PCBs\Receiver\Images\simple_433_receiver-F_Cu.svg" width="700" alt="Receiver top layer">
</a>

<a href="PCBs\Receiver\Images\simple_433_receiver-B_Cu.svg">
  <img src="PCBs\Receiver\Images\simple_433_receiver-B_Cu.svg" width="700" alt="Receiver bottom layer">
</a>

## Antenna design and matching
I have already started using my VNA to characterize monopole wire antennas and tested out different designs to compare performance.

I started with a straight wire monopole that was 18 cm long and kept shortening it until its resonant frequency was about 433 MHz. S11 was about -35 dB.

After that, I tried to create a helical wire antenna, but realized that it needed to be much longer (about 26 cm). Even then, S11 was -9 dB, which is not very good.

<p align="center">
  <img src="Media\straight_wire_antenna.jpg" width="48%">
  <img src="Media\helical_wire_antenna.jpg" width="48%">
</p>

<a href="Media\helical_wire_VNA.png">
  <img src="Media\helical_wire_VNA.png" width="700" alt="Helical_antenna_VNA_measurements">
</a>


## PCB fabrication
After my design is approved, I will manufacture these PCBs using the toner transfer method.

1) I will print my PCB designs onto glossy magazine paper.
2) I will tape those designs onto pieces of copper-clad board while making sure that the designs on both sides line up.
3) I will then dilute the acetone to 75% and rub it onto the pieces of magazine paper, making sure to apply enough pressure for the design to transfer well.
4) The acetone releases the toner from the magazine paper, and the pressure helps the toner stick to the copper.
5) After a few minutes, I will remove the magazine paper and put the PCB into iron(III) chloride.
6) After the PCB has finished etching, I will wash it and use a 0.5 mm drill bit to drill the via holes and a larger drill bit for the through-hole (THT) holes.
7) Then the PCB is ready for soldering. I will solder all components by hand.



## Future antenna matching
After I produce my PCBs, I will start designing the antennas. I will try to tune them as well as I can by changing the length and shape of the wire, but the remaining matching will be done using the matching networks on the PCBs.

## Future tests
After the PCBs are fully operational, I will conduct a few tests:
- Maximum range
- Maximum data rate


## Bill of materials

[Download BOM.csv](BOM.csv)

All components are already owned. No funding is needed.

| Part | Qty | Unit price (€) | Total (€) | Link |
|---|---:|---:|---:|---|
| 18pF capacitor | 2 | 0.0037 | 0.0074 | [LCSC](https://www.lcsc.com/product-detail/C5137620.html) |
| 1uF capacitor | 5 | 0.0152 | 0.0760 | [LCSC](https://www.lcsc.com/product-detail/C5199872.html) |
| 220pF capacitor | 1 | 0.0129 | 0.0129 | [LCSC](https://www.lcsc.com/product-detail/C388907.html) |
| 4.7pF capacitor | 1 | 0.0051 | 0.0051 | [LCSC](https://www.lcsc.com/product-detail/C1669.html) |
| 10pF capacitor | 1 | 0.0027 | 0.0027 | [LCSC](https://www.lcsc.com/product-detail/C106245.html) |
| 2.2uF capacitor | 1 | 0.0115 | 0.0115 | [LCSC](https://www.lcsc.com/product-detail/C57895.html) |
| 2.4pF capacitor | 1 | 0.0049 | 0.0049 | [LCSC](https://www.lcsc.com/product-detail/C27741.html) |
| 6pF capacitor | 1 | 0.0045 | 0.0045 | [LCSC](https://www.lcsc.com/product-detail/C37474.html) |
| 100nF capacitor | 1 | 0.0030 | 0.0030 | [LCSC](https://www.lcsc.com/product-detail/C52711259.html) |
| 0R resistor | 2 | 0.0011 | 0.0022 | [LCSC](https://www.lcsc.com/product-detail/C2907080.html) |
| 10k resistor | 2 | 0.0014 | 0.0028 | [LCSC](https://www.lcsc.com/product-detail/C49652949.html) |
| 100k resistor | 1 | 0.0014 | 0.0014 | [LCSC](https://www.lcsc.com/product-detail/C3016388.html) |
| 1k resistor | 3 | 0.0013 | 0.0039 | [LCSC](https://www.lcsc.com/product-detail/C2907002.html) |
| 180nH inductor | 1 | 0.0387 | 0.0387 | [LCSC](https://www.lcsc.com/product-detail/C6808019.html) |
| 27nH inductor | 2 | 0.0721 | 0.1442 | [LCSC](https://www.lcsc.com/product-detail/C98072.html) |
| 33nH inductor | 1 | 0.0408 | 0.0408 | [LCSC](https://www.lcsc.com/product-detail/C98073.html) |
| Blue LED | 2 | 0.0028 | 0.0056 | [LCSC](https://www.lcsc.com/product-detail/C51933294.html) |
| Red LED | 1 | 0.0035 | 0.0035 | [LCSC](https://www.lcsc.com/product-detail/C965799.html) |
| WF4455TD transmitter | 1 | 0.0889 | 0.0889 | [LCSC](https://www.lcsc.com/product-detail/C2886627.html) |
| MG6208T3-33 LDO | 2 | 0.0280 | 0.0560 | [LCSC](https://www.lcsc.com/product-detail/C22395365.html) |
| WF480RA receiver | 1 | 0.0898 | 0.0898 | [LCSC](https://www.lcsc.com/product-detail/C7434470.html) |
| 13.56 MHz crystal | 1 | 0.0910 | 0.0910 | [LCSC](https://www.lcsc.com/product-detail/C7528809.html) |
| 13.52127 MHz crystal | 1 | 0.0705 | 0.0705 | [LCSC](https://www.lcsc.com/product-detail/C41383240.html) |
| Double-sided copper clad | 1 | 1.00 | 1.00 | [RCL](https://rcl.lt/products/ipms1015d-montazine-plokste-stiklo-tekstolito-100x150mm-dvipuse) |
| Shipping | | | 0.00 | |
| **Estimated total** | | | **1.77** | |