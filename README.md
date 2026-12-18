# Error_Detection_Simulator
An interactive Data Communication &amp; Networking (DCN) desktop simulator built with Python and Tkinter that visualizes Even Parity, Odd Parity, Checksum, and CRC step-by-step—complete with 1-bit/2-bit noisy channel error injection and an on-screen terminal console.

# 📡 Interactive Error Detection Simulator

An interactive Python desktop application built with **Tkinter** to visualize how network error detection algorithms work at the bit level. Instead of acting as a black box that only outputs "Error" or "No Error," this tool prints every intermediate calculation—such as wrap-around carry addition in Checksum and notebook-style modulo-2 XOR division in CRC—inside an on-screen terminal console.

---

## ✨ Key Features

- **4 Error Detection Techniques:**
  - **Even Parity** & **Odd Parity:** Counts `1`s and appends the appropriate parity bit.
  - **Checksum:** Supports custom block sizes, automatic leading-zero padding, sequential binary addition with wrap-around carry, and 1's complement inversion.
  - **Cyclic Redundancy Check (CRC):** Supports custom generator polynomials and prints full notebook-style modulo-2 (XOR) division steps.
- **Noisy Channel Simulation:** Inject **No Error**, **1-Bit Error**, or **2-Bit Error** at user-specified bit indices to test each algorithm's reliability.
- **Automated Observation Summary:** Explains the outcome in plain English after every run—explicitly highlighting Parity's blind spot when a 2-bit error leaves the count of `1`s unchanged.
- **Interactive Tkinter GUI:** Clean desktop interface with dynamic input validation, parameter toggles, a dark terminal-style output console, and a clear-output button.
- **Zero External Dependencies:** Built 100% with Python 3's standard library.

---

## 🏗️ System Architecture

```text
User Input (Binary Data + Parameters)
        │
        ▼
   Sender Side      ──▶ Applies Even/Odd Parity, Checksum, or CRC
        │
        ▼
Transmission Channel ──▶ No Error / 1-Bit Flip / 2-Bit Flip
        │
        ▼
  Receiver Side     ──▶ Re-runs verification & prints Observation Summary
