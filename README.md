# simple_433
Simple 433 MHz Tx and Rx PCBs with custom matched antennas
<p align="center">
  <img src="PCBs\Transmitter\Images\simple_433_transmitter_3D_render.png" width="48%">
  <img src="PCBs\Receiver\Images\simple_433_receiver_3D_render.png" width="48%">
</p>


## Why this project?
I recently got a LiteVNA 64 and wanted to start experimenting with antennas. I decided to make this my first project. The frequency is managable, parts are cheap and I will have an opportunity to tune and antenna with my VNA.

## Project scope
This project includes 2 PCBs that will be manufactured at home using the toner transfer method and iron III chloride etchant. Additionally, wire antennas will be made from copper wire and tuned with my VNA. The values of the components in the matching networks will be chosen after antenna measurements.

## Project overview

<a href="Media\project_diagram.svg">
  <img src="Media\project_diagram.svg" width="700" alt="Project diagram">
</a>

This project includes only the RF PCBs, so seperate MCU dev boards or other signal sources or receivers are needed. There is also an LED on the receiver PCB, so the receiver MCU isn't necessary for very simple signals

## Design considerations

Frequency: 433MHz was chosen because it is easier to work with than with 2.4GHz and the components are quite abundant
RF ICs: the WF4455 and the WF480RA were chosen because they were the cheapest RF ICs on LCSC.
Fabrication method: I decided to etch the PCBs myself because the shipping from JLCPCB takes a long time and I also wanted to experiment with this method.
PCB stackup: a 2 layer 1.5mm PCB was chosen because a ground plane is necessary for good RF performance and 2 layer PCBs are manufacturable with DIY etching solutions
Antenna type: I choose a DIY monopole wire antenna because I wanted to experiment with antenna tuning and a 433 MHz PCB antenna would be too large.

## Transmitter PCB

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

I started with a straight wire monopole at 18cm and kep shortening it until it's resonant frequency was at about 433 MHz. S11 was at about -35 dB.

After that, I tried to create a helical wire antenna, but realized that it needed to be much longer (about 26cm) and even then it's S11 was -9 dB which is not very good.

<p align="center">
  <img src="Media\straight_wire_antenna.jpg" width="48%">
  <img src="Media\helical_wire_antenna.jpg" width="48%">
</p>

<a href="Media\helical_wire_VNA.png">
  <img src="Media\helical_wire_VNA.png" width="700" alt="Helical_antenna_VNA_measurements">
</a>

