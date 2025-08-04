# 🔢 4-Bit Adder-Subtractor Circuit (CD4511 + 74LS83 + CD4070)

This project is a hardware-only 4-bit binary adder-subtractor circuit built using DIP switches, TTL logic ICs, and seven-segment displays. It performs addition and subtraction of two 4-bit binary numbers using no microcontrollers — just pure logic.

![Project Image](Images/schematic1.png)

---

## ⚙️ Features

- Performs **4-bit addition and subtraction** using TTL logic.
- **No microcontroller** – completely logic gate-based.
- **Inputs via two 4-pin DIP switches** for operands A and B.
- **Push-button toggle** for selecting between addition and subtraction.
- **Result displayed on 3 seven-segment displays** (0–9 range only).
- **CD4511 BCD to 7-segment decoders** for driving displays.
- **74LS83 4-bit binary full adder** used for arithmetic.
- **CD4070 XOR gates** used for 2’s complement subtraction.
- **Binary inputs and output shown using LEDs.**

---

## 📦 Components Used

| Component      | Quantity | Function                         |
|----------------|----------|----------------------------------|
| 74LS83         | 1        | 4-bit binary full adder          |
| CD4070         | 1        | XOR gates for subtraction logic  |
| CD4511         | 3        | BCD to 7-segment decoder/drivers |
| 7-Segment Display (Common Cathode) | 3 | For input A, input B, and result |
| DIP Switch (4-pin) | 2    | Binary input for A and B         |
| Push-button    | 1        | Add/Subtract toggle              |
| LEDs           | 8        | Show binary input/output states  |
| Resistors      | 330Ω     | Current limiting for LEDs and displays |
| Capacitors     | (optional) | Debounce filtering              |
| Power Supply   | 5V       | Logic level supply               |

---

## 🔍 Circuit Description

- **Addition/Subtraction Toggle**:
  - A push button selects between **addition** (0) and **subtraction** (1).
  - This toggle controls XOR gates (CD4070) to conditionally invert operand B (for subtraction).

- **Binary Input Selection**:
  - Two 4-bit DIP switches represent operands A and B.
  - These are connected directly to the inputs of the XOR gates and the 74LS83 adder.

- **BCD Output Limitation**:
  - Though the adder supports 4-bit values (0–15), the circuit is designed to only **display 0–9** due to BCD limitation of CD4511 + 7-segment.

- **Display Driver Logic**:
  - Each of the three CD4511 ICs decodes BCD to 7-segment for:
    - Operand A
    - Operand B
    - Result (only 0–9 shown)

- **LED Indicators**:
  - 4 LEDs show **binary input state**
  - 4 LEDs show **binary result from adder output**

---

## 📁 Project Folder Structure

