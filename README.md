# microcraft

The actual world's smallest Minecraft server, on a tiny PCB.

## What this is

microcraft is a 1.5x1.5cm board that runs [bareiron](https://github.com/p2r3/bareiron), a size-optimized C implementation of the Minecraft server, on an ESP32-C3. I made it as small as I could, with rounded corners, to see how far I could push the size of a working PCB.

## Features

- Runs a Minecraft server from a board smaller than a dime
- Built around the ESP32-C3, so it connects over Wi-Fi
- Serves on your local network, so you can join from any device on the same LAN
- Designed in KiCad, with fabrication outputs included in the repo

## Getting started

1. Get a board from this project, or fabricate one using the files in this repo.
2. Check the pin definitions. If you're using this board, change them to the ones for this layout. If you're not sure, try the defaults first, since they may work as-is.
3. Configure your Wi-Fi network credentials so the ESP32-S3 can connect.
4. Power the board. It should open the server on your LAN.
5. Find the board's address on your network, join it from Minecraft, and enjoy.

## Pictures

### Completed PCB

**will do later when i receive it**

### Front of board

<img width="3840" height="2160" alt="top_4k_render" src="https://github.com/user-attachments/assets/5ea1b33f-3662-40af-9fd9-64e20971deb7" />

### Back of board

<img width="3840" height="2160" alt="bottom_4k_render-Upsiade down angle" src="https://github.com/user-attachments/assets/00093781-4630-488d-af83-bac10e04aaa8" />

### Schematic

<img width="1148" height="794" alt="image" src="https://github.com/user-attachments/assets/566eb2ca-2f27-4942-98cc-d4046cf83d92" />

## Why I made it

I've been interested in pushing the limits of how small I can make my PCBs. tinycraft is one project in that series, and I hope more come later.


## Building it yourself

Fabrication outputs are included in this repo, where you can order the board from most commercial fabs. I personally use JLC for most stuff as they are the cheapest.

I highly recommend getting PCBA service, as this board is extremely small and hard to hand solder.

Follow the guide in [bareiron's](https://github.com/p2r3/bareiron) repo to flash the firmware and join
