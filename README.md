# Kebo
KEBO is a small desk robot that I built using the Waveshare ESP32-S3 LCD 1.28 board.The robot displays a cute animated face with blinking eyes. Its eyes also move depending on how I will tilt the device. 

# Features

| App | What it does |
| --- | --- |
| **Eyes** (home) | Blinking orange eyes that look where you tilt the board. Any BOOT press opens the menu; the face returns after 10 s idle. |
| **MAZE** | Tilt the board to roll a ball through the rings of a round labyrinth to the hole in the middle. 4 levels, best times are saved. |
| **STEPS** | Step counter with a 10 000 step goal ring, cadence ring, a running figure, distance (km) and energy (kcal). Counts in the background and is saved to flash, so it survives power-off. |
| **TIMER** | Kitchen timer. Pick a preset (1, 3, 5, 10, 15, 30 min), then flip the board over and back to start; flip again to pause or resume. The picture rotates to stay upright. |
| **SCALE** | Slide the board along an object and read its length in cm. |

## Hardware

- Waveshare ESP32-S3-LCD-1.28 (non-touch version), 16 MB flash, 2 MB PSRAM
- GC9A01 display (SPI), QMI8658 IMU (I2C, SDA = GPIO6, SCL = GPIO7), BOOT button (GPIO0)(connected internally on board)
- A 3.7 V Li-ion battery can go on the MX1.25 2-pin connector. the board charges it over USB)

## Design

Here I designed the enclosure for my project using onshape mobile app 

![](assets/18.jpg)



## 3D CAD Design

The kebo enclosure was designed using Onshape.

[View 3D CAD Model](https://cad.onshape.com/documents/a40a51b9b71a76a43620b545/w/b8a0929d040801f687472450/e/8f40fdc4d587ee5fdf9b38cf)


## SCHEMATIC 

Since, there is no PCB for my project the schematic for my project is

![](hardware/schematic.jpg)
  


## Bill of Materials (BOM)

Item #| Designator| Component| Type| Qty| Unit Price (INR)| Total (INR)| Vendor| Funding| Specification / Value
1| U1| Waveshare ESP32-S3-LCD-1.28| Part| 1| ₹1,979.00| ₹1,979.00| "Robu.in" (https://robu.in/product/waveshare-esp32-s3-development-board-32-bit-lx7-dual-core-processor-integrates-gc9a01-display-driver-chip-with-1-28inch-ips-round-lcd/)| Grant| Non-touch, 240×240 GC9A01 round IPS LCD, QMI8658 IMU, USB-C (SKU: R101209)
2| BT1| 3.7V 480mAh Li-Po Battery| Part| 1| ₹108.00| ₹108.00| "Quartz Components" (https://quartzcomponents.com/products/3-7v-480mah-li-po-rechargeable-battery-1)| Grant| Single-cell rechargeable pouch cell KP 502030, 30.8×20×5.5mm (SKU: BCL-QC1304)
3| SW1| Slide Switch SS-12D00 1P2T| Part| 1| ₹1.61| ₹1.61| "Robu.in" (https://robu.in/product/1-month-warranty-255/)| Grant| 3-pin mini SPDT slide switch, DC 50V 0.5A (SKU: 1883688)
4| J1| WAFER-MX1.25-2PJK-XUNPU| Part| 1| ₹0.65| ₹0.65| "Robu.in" (https://robu.in/product/wafer-mx1-25-2pjk-xunpu-25%E2%84%8385%E2%84%83-1-25mm-1x2p-picoblademx-1-25-2-1-without-a-buckle-p1-25mm-housings-wire-to-board-wire-to-wire-rohs/)| Grant| 1.25mm pitch, 1×2P PicoBlade female wire-to-board housing (SKU: R218897)
5| ENC1 / ENC2| 3D-Printed Enclosure (Main Body + Rear Lid)| 3D Printed| 1| ₹96.00| ₹96.00| "Robu.in" (https://robu.in/3d-printing-service/)| Grant| Custom 46×46×20mm shell, 0.25mm snap-fit lid, Yellow PETG, 0.1mm high quality, 20% infill (15.15g)
6| SHIP| Total Shipping| Shipping| 1| ₹50.00| ₹50.00| "Quartz Components" (https://quartzcomponents.com/)| Grant| Free on Robu.in (order > ₹500) + ₹50 Quartz Components shipping

Total Project Cost

Description| Amount (INR)
Components| ₹2,185.26
Shipping| ₹50.00
Grand Total| ₹2,235.26
