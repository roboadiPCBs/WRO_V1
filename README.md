# VERTEX V1 — ESP32-WROOM Factory Rover Carrier PCB

I designed this custom 2-layer carrier PCB in KiCad to serve as the central control and sensor hub for VERTEX, an autonomous factory safety and material-handling rover. Instead of relying on loose breadboard connections that fail during movement, the ESP32S 38-pin board, motor driver headers, gas sensor, and ultrasonic sensor all connect cleanly onto one compact board with filtered power rails.

## What's on the Board & Hardware Stack

- **Brain:** ESP32S 38-Pin Development Board (mounted on dual 19-pin headers `J1`, `J2` to run the control loop and host a live Wi-Fi dashboard)
- **Motor Drivers & Drivetrain:** MX1508 Dual H-Bridge DC Motor Driver modules wired to PCB headers `J10` (`A_1`, `A_2`, `B_1`, `B_2`) and `J11` (`C_1`, `C_2`, `D_1`, `D_2`) driving four 100RPM 3–6V BO gear motors with rubber tires
- **Gas Sensor:** MQ-2 Gas Sensor Module connected to PCB header `J8` for detecting smoke, LPG, and harmful industrial gases
- **Obstacle Sensor:** HC-SR04 Ultrasonic Sensor Module connected to PCB header `J7` for front collision avoidance
- **Power & Charging:** 18650 3.7V 3000mAh Li-ion batteries in a 3-cell holder with a TP4056 USB Type-C charging/protection module, filtered on the PCB via `+5V` (`J9`), `VIN`, bulk electrolytic capacitors (`C1`, `C2`), and resistors (`R1`–`R4`)

## Pinout

| Part | Header / Label | PCB Designator | What it does |
| :--- | :--- | :--- | :--- |
| **ESP32S (38-Pin)** | `38-pin` | `J1` / `J2` | Main Wi-Fi microcontroller & web dashboard host |
| **Left Motors (A & B)** | `A_1, A_2, B_1, B_2` | `J10` | PWM signals to MX1508 Driver #1 (Left BO motors) |
| **Right Motors (C & D)** | `C_1, C_2, D_1, D_2` | `J11` | PWM signals to MX1508 Driver #2 (Right BO motors) |
| **Spare / Gripper Output** | `AUX` | `J3`–`J6` | PWM signals to MX1508 Driver #3 / block pickup mechanism |
| **MQ-2 Gas Sensor** | `MQ2 / GAS SENSOR` | `J8` | Analog/digital harmful gas & smoke detection input |
| **Ultrasonic Sensor** | `ULTRASONIC SENSORS` | `J7` | Front obstacle distance measurement (`TRIG` / `ECHO`) |
| **Power Rail** | `+5V` / `VIN` | `J9` / `C1` / `C2` | Filtered logic and sensor power distribution |

## Bill of Materials (Quartz Components Cart)

| Component | SKU | Qty | Total Price (INR) |
| :--- | :--- | :--- | :--- |
| **ESP32S 38-Pin Development Board (WiFi + Bluetooth)** | `DVB-QC0404` | 1 | ₹378.00 |
| **2 DC 100RPM 3–6V BO Gear Motor with 2 Rubber Tires (Kit)** | `KIT-QC4455` | 2 *(4 motors)* | ₹240.00 |
| **18650 Li-ion 3.7V 3000mAh Rechargeable Battery** | `BCL-QC0012` | 3 | ₹213.00 |
| **MX1508 Dual H-Bridge DC Stepper Motor Driver Module** | `MOD-QC0832` | 3 | ₹99.00 |
| **MQ-2 Gas Sensor Module** | `MOD-QC0271` | 1 | ₹96.00 |
| **Ultrasonic Sensor Module (HC-SR04)** | `MOD-QC0012` | 1 | ₹72.00 |
| **Jumper Wire Combo (M-M, M-F, F-F)** | — | 1 | ₹52.00 |
| **3-Cell 18650 Lithium Battery Holder** | `BCL-QC2016` | 1 | ₹29.00 |
| **TP4056 Battery Charging Protection Module (Type-C)** | `BCL-QC0875` | 1 | ₹15.00 |
| **Total Cart Subtotal** | | | **₹1,194.00** |

## How to Assemble & Use It

### 1. Mounting the Brain & Sensors
1. Solder the female headers (`J1`, `J2`) onto the VERTEX V1 PCB and seat the **38-pin ESP32S** board firmly, matching the `VIN` and `GND` silkscreen labels.
2. Connect the **HC-SR04 Ultrasonic Sensor** to header `J7` (`VCC`, `TRIG`, `ECHO`, `GND`) using female-to-female jumper wires and mount it at the front bumper.
3. Connect the **MQ-2 Gas Sensor** to header `J8` (`VCC`, `GND`, `DO`, `AO`) and mount it on the top deck with open airflow.

### 2. Wiring the MX1508 Motor Drivers & BO Motors
1. Wire `J10` (`A_1`, `A_2`, `B_1`, `B_2`) on the PCB to `IN1`–`IN4` of the first **MX1508 Dual H-Bridge** module, and connect its `MOTOR-A` / `MOTOR-B` outputs to the two left **100RPM BO gear motors**.
2. Wire `J11` (`C_1`, `C_2`, `D_1`, `D_2`) on the PCB to `IN1`–`IN4` of the second **MX1508** module, and connect its outputs to the two right **BO gear motors**.
3. Use the third **MX1508** module on `J3`–`J6` to drive the front color-block pickup/gripper actuator.

### 3. Power & Battery Charging Setup
1. **Battery Configuration:** The **MX1508 drivers** (max 10V, recommended 3–6V) and **100RPM BO motors** (rated 3–6V) run best on **1S (3.7V–4.2V) in parallel** or a **5V regulated rail**. If wiring the 3-cell holder in series (~11.1V–12.6V), step the voltage down to 5V before feeding the MX1508 drivers and ESP32 `VIN` pin.
2. **Charging:** The **TP4056 Type-C module** charges single-cell (3.7V / 4.2V max) Li-ion packs. Charge individual 18650 cells (or parallel-wired cells) via USB Type-C until the blue indicator LED turns on before disconnecting and powering the rover.

### 4. Flashing & Running the Rover
1. Open `firmware/vertex_dashboard.ino` in the Arduino IDE, select **ESP32 Dev Module**, and flash the ESP32S over USB.
2. Power on the rover, connect your phone or laptop to the **VERTEX Wi-Fi Dashboard**, and launch the Python + OpenCV color-block vision script to begin autonomous sorting and gas monitoring.

## Folder Layout

```text
├── README.md
├── bom.csv
├── images/
│   ├── cart.png               # Quartz Components & PCB checkout screenshots
│   ├── pcb_3d.png             # 3D render from KiCad
│   └── schematic.png          # Circuit schematic
├── production/
│   ├── gerbers.zip            # Gerber & drill files
│   ├── vertex_bom.csv         # KiCad BOM export
│   └── vertex_positions.csv   # Component placement file
├── src/
│   ├── vertex_v1.kicad_pro
│   ├── vertex_v1.kicad_sch
│   └── vertex_v1.kicad_pcb
└── firmware/
    └── vertex_dashboard.ino   # ESP32S code for Wi-Fi dashboard, motors & sensors
```

## Hardware & Design Screenshots

![Circuit Schematic](images/schematic.png)
![3D PCB Render](images/pcb_3d.png)
![Vendor Cart](images/cart.png)
![Quartz Cart 1](images/Screenshot_20261229_201034.jpg)
![Quartz Cart 2](images/Screenshot_20261229_201042.jpg)
![Quartz Cart 3](images/Screenshot_20261229_201052.jpg)

