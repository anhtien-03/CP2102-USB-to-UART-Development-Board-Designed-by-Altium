Schematics
<img width="1165" height="637" alt="image" src="https://github.com/user-attachments/assets/41bae605-1ae7-4abc-9b48-b510045b9030" />




<img width="1075" height="347" alt="image" src="https://github.com/user-attachments/assets/2367b6bb-c043-4598-96f9-acd65bdb45e3" />
PCB Layout


<img width="1290" height="378" alt="image" src="https://github.com/user-attachments/assets/795ff942-abc2-49aa-a5ab-5430644dd139" />
3D mặt trước

<img width="1125" height="382" alt="image" src="https://github.com/user-attachments/assets/f61c7dfe-f8b2-4ad7-be65-b27c6ab15f1d" />
3D mặt sau


# CP2102-USB-to-UART-Development-Board-by-Altium
# CP2102-USB-to-UART-Development-Board-by-Altium

A personal PCB design project developed for learning and improving practical skills in **schematic design and PCB layout using Altium Designer**.

The project is based on the **CP2102 USB-to-UART bridge** and provides an interface between a computer and UART-based embedded systems.

The main purpose of this project is to practice the complete PCB design workflow, from schematic capture to PCB layout and 3D visualization.

---

## Project Overview

The board is designed as a simple USB-to-UART development board using the **CP2102** USB-to-UART bridge.

Through this project, I focused on developing practical skills in:

* Schematic design
* Component selection
* PCB footprint assignment
* Component placement
* PCB routing
* Power and ground design
* USB interface design
* Design Rule Check (DRC)
* PCB 3D visualization

---

## Main Features

* CP2102 USB-to-UART bridge
* USB interface
* UART interface
* USB ESD protection
* Power filtering and decoupling
* Status indicators
* Compact PCB design
* 2-layer PCB

---

## Schematic

The schematic was designed using **Altium Designer**.

The circuit contains several main functional blocks:

* USB interface
* USB ESD protection
* CP2102 USB-to-UART bridge
* Power supply and filtering
* Decoupling capacitors
* UART interface
* Indicator circuitry

![Schematic](https://github.com/user-attachments/assets/41bae605-1ae7-4abc-9b48-b510045b9030)

The schematic was created as a learning exercise to improve my understanding of:

* Reading and interpreting IC datasheets
* Designing circuits based on reference information
* Organizing circuits into functional blocks
* Power and signal connections
* Protection components
* Decoupling capacitors
* Schematic readability and organization

---

## PCB Layout

The PCB layout was designed in **Altium Designer** based on the completed schematic.

![PCB Layout](https://github.com/user-attachments/assets/2367b6bb-c043-4598-96f9-acd65bdb45e3)

During the layout process, I focused on:

* Logical component placement
* Keeping related components close together
* Minimizing unnecessary routing
* Keeping USB signal paths short and clean
* Proper placement of decoupling capacitors
* Power and ground routing
* Reducing unnecessary vias
* Maintaining appropriate clearances
* Applying PCB design rules

The layout process helped me better understand how schematic decisions affect the physical implementation of a PCB.

---

## 3D Visualization

The completed PCB was reviewed using the **3D PCB environment in Altium Designer**.

### Front View

![PCB 3D Front](https://github.com/user-attachments/assets/795ff942-abc2-49aa-a5ab-5430644dd139)

The front-side 3D view was used to review:

* Component placement
* Component orientation
* USB connector position
* UART header position
* Overall board dimensions
* Mechanical arrangement

### Back View

![PCB 3D Back](https://github.com/user-attachments/assets/f61c7dfe-f8b2-4ad7-be65-b27c6ab15f1d)

The back-side view was used to inspect the PCB structure, routing, and overall board appearance.

---

## Design Considerations

Although this is primarily a learning project, several practical PCB design considerations were taken into account.

### Component Placement

Components were grouped according to their functional roles in order to keep related connections short and make the PCB easier to route.

### USB Interface

The USB interface was placed close to the CP2102 to reduce unnecessary routing distance.

The USB signal traces were routed with the goal of maintaining a clean and direct signal path.

### Decoupling

Decoupling capacitors were placed near the corresponding power connections to provide local high-frequency filtering and improve power integrity.

### Ground

A ground plane was used to provide a low-impedance return path and help reduce unnecessary current-loop areas.

---

## Design Verification

The design was reviewed using Altium Designer's design verification features.

The verification process includes:

* Electrical Rule Check (ERC)
* Design Rule Check (DRC)
* Schematic-to-PCB synchronization
* PCB connectivity verification
* 3D inspection

> This project is primarily an educational project and has not been developed as a production-certified USB interface.

---

## What I Learned

This project helped me develop practical experience in both schematic design and PCB layout.

### Schematic Design

* Reading IC datasheets
* Understanding reference circuits
* Designing supporting circuitry
* Power and signal connections
* Component selection
* Footprint assignment
* Organizing a schematic into functional blocks

### PCB Layout

* Component placement strategy
* Signal routing
* Power routing
* Ground plane design
* Decoupling capacitor placement
* Via usage
* Clearance and design rules
* PCB layout optimization

### Altium Designer

This project allowed me to practice the basic PCB design workflow:

```text
Schematic
    ↓
Component & Footprint Assignment
    ↓
PCB Creation
    ↓
Component Placement
    ↓
Routing
    ↓
Design Rule Check
    ↓
3D PCB Review
```

---

## Challenges and Future Improvements

As a learning project, the main objective was to understand the PCB design process and improve my practical skills.

For future revisions, I would like to further improve:

* USB differential-pair routing
* USB signal integrity
* Power and ground distribution
* ESD protection
* EMI/EMC considerations
* Test point placement
* Component placement optimization
* PCB size optimization
* Design for manufacturing (DFM)
* PCB fabrication and assembly process

---

## Project Files

The repository contains the Altium Designer project files and supporting documentation.

```text
CP2102-USB-to-UART-Development-Board/
│
├── Altium/
│   ├── Schematic/
│   ├── PCB/
│   └── Libraries/
│
├── Documentation/
│   ├── schematic.png
│   ├── pcb-layout.png
│   ├── pcb-3d-front.png
│   └── pcb-3d-back.png
│
└── README.md
```

---

## Tools

* **Altium Designer**
* **Git**
* **GitHub**

---

## Project Purpose

This project was created as a personal learning project to develop practical PCB design skills.

The main goal was to practice the complete workflow:

> **Design the schematic → Create the PCB layout → Verify the design → Review the final board**

This project is part of my ongoing learning journey toward developing stronger skills in **PCB Design and Hardware Engineering**.

---

## Author

**Sâu**

Personal PCB design and hardware engineering project.
