# RF Switch Design

An RF switch board. Schematic, PCB, BOM, pick and place, 3D model and gerbers.

Read `CASE_STUDY.pdf` first for the engineering write up.

## What it solves

The project sits in RF front end design for test and measurement and for multi antenna radios. A radio that has more antennas than radio chains, a four antenna receiver against a two chain front end for example, needs a switch fabric in between that routes any antenna to any chain. A test bench measuring a DUT against a network analyser through different ports needs the same. The naive build uses an off the shelf evaluation board that has the switch in the middle and not much else, which makes it expensive per channel and hard to fit into a real enclosure. This design puts the switch on a board sized for the enclosure the client picked, with the control lines exposed on a header the operator can drive from a microcontroller or directly from the test bench host.

## Files

| File | What it is |
|---|---|
| `SCH_Schematic1_2025-12-29.pdf` | Schematic. |
| `PCB_PCB1_2025-12-29.pdf` | PCB artwork. |
| `Gerber_PCB1_2025-12-29.zip` | Manufacturable gerber set. |
| `BOM_Board1_PCB1_2025-12-29.xlsx`, `PickAndPlace_PCB1_2025-12-29.xlsx` | BOM and pick and place. |
| `3D_PCB1_2025-12-29.step` | 3D model for the enclosure fit check. |
| `Visuals/` | Renders and screenshots used in the case study. |

## Stack

RF SPDT switch with logic level control lines, EasyEDA Pro for schematic and PCB, low loss substrate.
