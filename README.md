# Fastest Finger First Buzzer System (Logisim) 🚨

[![Logisim](https://img.shields.io/badge/Simulation-Logisim-red?style=flat-square)](http://www.cburch.com/logisim/)
[![Library](https://img.shields.io/badge/Library-Logi7400DIP-blue?style=flat-square)]()
[![Hardware](https://img.shields.io/badge/Hardware-TTL%207474%20%7C%207476%20ICs-orange?style=flat-square)]()

A hardware-accurate simulation of a multi-contestant "Fastest Finger First" quiz buzzer lockout circuit. Built in Logisim utilizing the standard `logi7400dip` IC package library to model realistic TTL flip-flop behavior and propagation-speed arbitration.

---

## ⚡ How It Works

1. **First-In Priority Latch:** When any contestant presses their pushbutton, the corresponding flip-flop flips state, illuminating that player's LED.
2. **Instant Hardware Lockout:** The output instantly feeds back into the shared enable/reset network, disabling the clock/trigger line for all competing contestants. Any subsequent press by another contestant is completely ignored.
3. **Master Reset:** The game host retains a dedicated reset line to clear all latches for the next round.

---

## 📦 Components Used

- **`logi7400dip.circ`**: DIP simulation library for 7400-series TTL chips.
- **TTL 7474 / 7476 ICs**: Dual D / J-K Flip-Flops with asynchronous Set ($\overline{\text{PRE}}$) and Clear ($\overline{\text{CLR}}$).
- **Control Logic:** Debounced momentary inputs, indicator LEDs, and master host reset toggle.

---

## 🚀 Running the Simulation

1. Download [Logisim](http://www.cburch.com/logisim/) or Logisim-Evolution.
2. Clone this repo:
   ```bash
   git clone https://github.com/BytePaladin/Fastest-Finger-Presser-using-Logisim.git
   ```
3. Open `fastestfinger-gateview-7476.circ` in Logisim. Ensure `logi7400dip.circ` is located in the same directory.
4. Enable simulation (**Simulate > Simulation Enabled** or `Ctrl + E`).
5. Use the Poke tool to press contestant buttons and observe the lockout latching mechanism.
