# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Jebin Sundar S | **Reg. No.:** | 26019457|
|---|---|---|---|
| **Date:** | 21-11-2026 | **Batch / Section:** | 26ODJ102|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1600" height="771" alt="WhatsApp Image 2026-12-05 at 7 37 52 PM" src="https://github.com/user-attachments/assets/fce120a6-f6f1-4f49-9ba8-cc002224fe6e" />


### B. Load regulation

<img width="1600" height="655" alt="WhatsApp Image 2026-12-05 at 8 29 22 PM" src="https://github.com/user-attachments/assets/baed4420-1e63-46f4-a2a2-860ebd78bbb2" />


## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="562" height="293" alt="Screenshot 2026-12-05 185856" src="https://github.com/user-attachments/assets/a4bc4885-9f2b-45da-b652-7dab9af019e0" />


### B. Load regulation – simulation

<img width="935" height="431" alt="Screenshot 2026-12-05 185929" src="https://github.com/user-attachments/assets/9beca135-1072-4e2e-a9e5-221103669205" />


## TABULATION

### A. Line regulation 

<img width="1600" height="779" alt="WhatsApp Image 2026-12-05 at 7 38 23 PM" src="https://github.com/user-attachments/assets/9924c959-2c76-4d9a-86b4-6fa64933a821" />


### B. Load regulation 
<img width="1600" height="749" alt="WhatsApp Image 2026-12-05 at 8 29 23 PM" src="https://github.com/user-attachments/assets/914ca671-5c33-4e9c-8bbf-5c9ec7b7fe47" />




## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="738" alt="WhatsApp Image 2026-12-05 at 7 38 24 PM" src="https://github.com/user-attachments/assets/5da8bdc4-88e4-4c32-be83-786bbd5f600d" />


### B. Load regulation (RL vs Vo)

<img width="1600" height="767" alt="WhatsApp Image 2026-12-05 at 8 29 23 PM (1)" src="https://github.com/user-attachments/assets/7690f592-3f57-4f10-a699-060ca778a93a" />


## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
