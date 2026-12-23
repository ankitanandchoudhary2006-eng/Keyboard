# Keyboard

<img width="1163" height="710" alt="Screenshot 2026-12-14 174422" src="https://github.com/user-attachments/assets/38c8407e-8951-48e5-b8ef-8081b78db710" />
<img width="1302" height="601" alt="Screenshot 2026-12-14 174354" src="https://github.com/user-attachments/assets/6a8fdc4b-065e-4716-8710-7c5108d8fd44" />


I made a custom 60% layout keyboard which has per swich diode for ghosting protection and it has hotswaps So that we can change the switches anytime as per our wich . The MCU is based on STM32F072CBT6 and we have designed the circuit using  a custom chip to save space (instread of a module). PCB was designed in Kicad and CAD was made in Fusion.

### Features
- Based on STM32F072CBT6 Chip
- Has 60% Compact layout
- uses diodes for ghosting prevention

## NOTE
**I transfered this project  from forge to expedition**

### Built  Instructions

The built for the keyboard is very simple  first add the PCB to the base layer print and screw all the connector then onto the top layer print add all the switches onto it then add the stabalizer to the pcb and at the end before closing the case connect the USB-C of the keyboard to the Laptop/PC and using cube ide upload the code onto the keyboard and press the reset butttom on the keyboard. after that the firmware will be uploaded on the keyboard . After that just bring everthing together and screw the top layer to the bottom layer then then add the keycap and that is it . The Keyboard is ready. 

# BOM - Bill of Materials

## Components

| Component | Qty | Total Price (USD) | Purchase Link |
|---|---:|---:|---|
| 4.7uF Capacitor | 2 | $0.226 | [JLCPCB](https://jlcpcb.com/partdetail/24469-CL05A475MP5NRNC/C23733) |
| 100nF Capacitor | 4 | $0.0552 | [JLCPCB](https://jlcpcb.com/partdetail/1877-CL05B104KO5NNNC/C1525) |
| 1uF Capacitor | 4 | $0.110 | [JLCPCB](https://jlcpcb.com/partdetail/53938-CL05A105KA5NQNC/C52923) |
| 10uF Capacitor | 1 | $0.394 | [JLCPCB](https://jlcpcb.com/partdetail/16204-CL05A106MQ5NUNC/C15525) |
| PRTR5V0U2X | 1 | $0.3762 | [JLCPCB](https://jlcpcb.com/partdetail/TECHPUBLIC-PRTR5V0U2X/C2827688) |
| 1N4148W Diode | 60 | $1.6616 | [JLCPCB](https://jlcpcb.com/partdetail/ST_Semtech-1N4148W/C81598) |
| 500mA Fuse | 1 | $0.2538 | [JLCPCB](https://jlcpcb.com/partdetail/TECHFUSE-nSMD050/C69688) |
| 2N7002 MOSFET | 1 | $0.158 | [JLCPCB](https://jlcpcb.com/partdetail/9040-2N7002/C8545) |
| 5.1k Resistor | 2 | $0.028 | [JLCPCB](https://jlcpcb.com/partdetail/26648-0402WGF5101TCE/C25905) |
| 33k Resistor | 1 | $0.038 | [JLCPCB](https://jlcpcb.com/partdetail/26522-0402WGF3302TCE/C25779) |
| 10k Resistor | 1 | $0.030 | [JLCPCB](https://jlcpcb.com/partdetail/26487-0402WGF1002TCE/C25744) |
| 100k Resistor | 1 | $0.018 | [JLCPCB](https://jlcpcb.com/partdetail/26484-0402WGF1003TCE/C25741) |
| Tactile Switch | 1 | $0.215 | [JLCPCB](https://jlcpcb.com/partdetail/XKBConnection-TS_1187A_B_AB/C318884) |
| XC6206P332MR | 1 | $0.690 | [JLCPCB](https://jlcpcb.com/partdetail/TorexSemicon-XC6206P332MRG/C5446) |
| STM32F072CBT6 | 1 | $5.518 | [JLCPCB](https://jlcpcb.com/partdetail/STMicroelectronics-STM32F072C8T6/C80488) |
| USB Type-C Connector | 1 | $0.3738 | [JLCPCB](https://jlcpcb.com/partdetail/Korean_HropartsElec-TYPE_C_31_M12/C165948) |
| HOTSWAP Socket | 61 | $0.00 (Already Have) | [Meckeys](https://meckeys.com/shop/accessories/keyboard-accessories/key-switches/kailh-hot-swap-socket/?attribute_pa_variations=white) |
|Stabalizers |1|0|https://meckeys.com/shop/accessories/keyboard-accessories/more/glorious-goat-stabilizers/|

## Manufacturing Cost

| Item | Price (USD) |
|---|---:|
| PCB Engineering Fee | $4.00 |
| PCB Board | $14.70 |
| Via Covering | $0.00 |
| **PCB Total** | **$18.70** |
| PCBA Setup Fee | $25.75 |
| Stencil | $8.27 |
| Components | $10.15 |
| Feeder Loading Fee | $24.80 |
| SMT Assembly | $1.43 |
| Packaging Fee | $0.51 |
| **PCBA Total** | **$70.91** |

## Additional Costs

| Item | Price (USD) |
|---|---:|
| 3D Printing | $11.29 |
| Shipping | $18.24 |

## Final Project Cost

| Category | Price (USD) |
|---|---:|
| PCB Fabrication | $18.70 |
| PCBA Assembly | $70.91 |
| 3D Printing | $11.29 |
| Shipping | $18.24 |
| **Grand Total** | **$119.14** |

**Total Project Cost: $119.14 USD**

## Schematics

<img width="772" height="513" alt="Screenshot 2026-11-13 121449" src="https://github.com/user-attachments/assets/9c15ccac-b7c6-45c3-8365-d55485701650" />
<img width="1003" height="512" alt="Screenshot 2026-11-17 002526" src="https://github.com/user-attachments/assets/3c2579e8-ad9c-4fda-b0e2-a8ef6af12179" />

## PCB

<img width="1046" height="372" alt="Screenshot 2026-11-17 001015" src="https://github.com/user-attachments/assets/fc62c576-1401-4f60-9790-c20e375c1988" />

## CAD
<img width="901" height="396" alt="Screenshot 2026-11-17 000537" src="https://github.com/user-attachments/assets/e3e25853-39b1-4ced-bff7-82a61b9a0c53" />
<img width="727" height="593" alt="Screenshot 2026-11-17 000504" src="https://github.com/user-attachments/assets/f9bfbd34-ef2d-4d10-a480-1f7f7d60e7f0" />
