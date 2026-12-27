# version0.65

version0.65 is an almost 65% keyboard. It is a bluetooth keyboard, using the SuperMini nRF52840 board, which is pin compatible with the nice!nano v2.
It has a built in battery along with a On/Off switch.

The keyboard is hotswap, with gateron hotswap sockets and a mix of Linear and Clicky switches.

The PCB was designed in KiCad and the case was designed in Autodesk Fusion. The footprints for the switches have been taken from the marbastlib library - https://github.com/ebastler/marbastlib

This Keyboard was made for Hack Club KEEB transferred to Hack Club Fabricate.

Note: This PCB has some minor issues. Refer to the last section in the README. Copy at your own risk.

<img width="8192" height="6144" alt="IMG20261221211103 jpg" src="https://github.com/user-attachments/assets/b6b08ca1-9193-492b-9a0a-ada8e2c1b991" />

https://youtu.be/G859ZkEXm0g - Demo

## Repository Guide
```
version1/
|── PCB/
|   |── version0.65.kicad_pro
|   |── version0.65.kicad_pcb
|   |── version0.65.kicad_sch
|   └── fp-lib-table
|
|── CAD/
|   |── Base/
|   |   |── version0.65-base-left.step
|   |   |── version0.65-base-middle.step
|   |   └── version0.65-base-right.step
|   |   
|   |──── Top/
|   |     |── version0.65-plate-left.step
|   |     └── version0.65-plate-right.step
|   |
|   |── version0.65-assembly.step
|   └── version0.65.f3z
| 
|── Production/   
|    |── gerbers.zip/
|    |
|    |── STL Files/
|    |   |─── version0.65-base/
|    |   |    |── version0.65-base-left.stl
|    |   |    |── version0.65-base-middle.stl
|    |   |    └── version0.65-base-right.stl
|    |   |
|    |   └─── version0.65-plate/
|    |        |── version0.65-plate-left.stl
|    |        └── version0.65-plate-right.stl
|    |
|    └── STEP Files/
|           |─── version0.65-base/
|           |      |── version0.65-base-left.step
|           |      |── version0.65-base-middle.step
|           |      └── version0.65-base-right.step
|           |
|           └──── version0.65-plate/
|                   |── version0.65-plate-left.step
|                   └── version0.65-plate-right.step
|
|── Assets/
|    |── Keycaps/
|    |── MX Switch/
|    └── nice!nano/
|
|── Firmware/
|
|── BOM.csv
|── journal.md
└── README.md
```

## Schematic
##### Overall Schematic
<img width="1016" height="549" alt="image" src="https://github.com/user-attachments/assets/34dda80b-e4b8-4236-bd8a-9264c9a206af" />

## PCB
##### PCB Front without GND Plane
<img width="979" height="347" alt="image" src="https://github.com/user-attachments/assets/2954b8de-9fa5-4e58-9e13-ef11f9f62b96" />

##### PCB Front with GND Plane
<img width="977" height="331" alt="image" src="https://github.com/user-attachments/assets/3d420cde-0ebe-418d-afc1-69940983a389" />

##### PCB Back without GND Plane
<img width="969" height="320" alt="image" src="https://github.com/user-attachments/assets/599930f8-021f-4ade-8995-a958e7287f5e" />

##### PCB Back with GND Plane
<img width="975" height="333" alt="image" src="https://github.com/user-attachments/assets/31202ad0-eb1e-44c1-bd29-3b3b04581050" />
 

## CAD
The case has been split to accomodate 3D printing. The plates and base have small pegs and holes for assembly.

#### Full Assembly
##### Top View
<img width="1802" height="632" alt="image" src="https://github.com/user-attachments/assets/92214875-ba38-41cf-b446-b80b7d66e409" />

#####  Side View
<img width="1067" height="587" alt="image" src="https://github.com/user-attachments/assets/82d46c1a-ea03-4869-85d6-421b16849d3e" />


#### Top Plate
##### Top View
<img width="1117" height="427" alt="image" src="https://github.com/user-attachments/assets/c715ee56-ba5f-47ae-be06-48de3e1cc8f9" />


#####  Side View
<img width="1376" height="808" alt="image" src="https://github.com/user-attachments/assets/6672e42e-1357-49d8-a15d-c7a2440e12be" />


#### Base
##### Top View
<img width="1340" height="502" alt="image" src="https://github.com/user-attachments/assets/4c8ece9a-752b-49e2-a0f1-0174c472d15c" />


#####  Side View
<img width="1297" height="747" alt="image" src="https://github.com/user-attachments/assets/2401a10d-4c0a-4cc0-8f6d-0faadc1b5ef3" />

 
## Firmware
version0.65 uses ZMK firmware. The firmware has been tested and is working. To flash, short the RST and GND pins together, hold, release then hold again, until a drive named NICENANO appears. Drag the .uf2 file into the drive and the device is flashed.

Firmware repository- https://github.com/NeerajR18/zmk-config-version0.65


## Bill of Materials
| Part Name | Quantity | Unit Price (USD) | Ext. Price (USD) | Link |
|-----------|---------:|-----------------:|-----------------:|------|
| nRF52840 Development Board (Compatible with nice!nano) | 1 | 8.00 | 8.00 | https://robu.in/product/promicro-nrf52840-development-board/ |
| Gradient Keycaps | 1 | 13.66 | 13.66 | https://stackskb.com/store/veekos-gradient-keycaps-cherry-profile-135-keys/ |
| Gateron Hotswap Sockets | 66 | 0.11 | 7.00 | https://stackskb.com/store/gateron-hotswap-sockets/ |
| Gateron G Pro 3.0 Switch (Pack of 10) | 7 | 2.10 | 14.71 | https://meckeys.com/shop/accessories/keyboard-accessories/key-switches/gateron-g-pro-3-0-switch/ |
| OS102011MA1QN1 | 1 | 0.38 | 0.38 | https://robu.in/product/os102011ma1qn1-ck-100ma-single-pole-double-throw-spdt-12v-10000-times-plugin-slide-switches-rohs/ |
| S2B-PH-SM4-TB | 1 | 0.42 | 0.42 | https://robu.in/product/s2b-ph-sm4-tblfsn-jst-1x2p-2p-ph-tin-2-25%E2%84%8385%E2%84%83-2a-1-2mm-copper-alloy-horizontal-attachment-smdp2mmsurface-mount%EF%BC%8Cright-angle-wire-to-board-connector-rohs/ |
| 1N4148W-T4 | 66 | 0.015 | 0.99 | https://sharvielectronics.com/product/1n4148w-t4-high-speed-fast-switching-diode-sod-123-package/ |
| YY503040-JST-PH | 1 | 2.31 | 2.31 | https://sharvielectronics.com/product/3-7v-1100mah-lipo-rechargeable-battery-with-jst-ph-2mm-connector/ |
| PCB from Robu | 5 | 8.83 | 44.28 | https://robu.in/ |
| Cherry Stabilizer Set (GEON AND C3) | 1 | 7.36 | 7.36 | https://neomacro.in/products/cherry-stabilizer-set-geon-and-c3?_pos=3&_sid=9a6134911&_ss=r |
| M3 Heatset Insert | 20 | 0.025 | 0.50 | https://onlyscrews.in/products/m3-x-3mm-brass-threaded-inserts |
| M3 × 16mm Screws | 20 | 0.023 | 0.46 | https://onlyscrews.in/products/hex-allen-csk-m3-x-16-screw-pack-of-20 |
| Shipping charges |-| - | 7 | - |
| **Total** |  |  | **107.07** |  |


## Known Issues

- While making the PCB, the schematic was wired in such a way that the switches in the far right (Planned to be mapped to Down Arrow and Right Arrow) have the same matrix value (ROW13, COL4) which causes them both to work as the same switch. This is a PCB error which cannot be reversed in this iteration. This cannot be fixed in firmware either unless the arrow keys are mapped to a different matrix position.

- The Bluetooth mode works to a certain extent, but with an external battery, it has not been tested.

- Case has not been tested. The keyboard is on a bare PCB. Since the keyboard is hotswap, it can easily be assembled later.
