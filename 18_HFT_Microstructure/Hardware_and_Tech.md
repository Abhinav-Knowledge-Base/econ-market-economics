# Hardware & Tech: Extreme System Design

HFT is the pinnacle of performance engineering. If you are using Python, you have already lost the race to a C++ machine. If you are using C++, you have already lost to an FPGA.

## 1. Low-Latency Software (C++)
- **Rule 1: No Memory Allocation**: `malloc` and `new` are too slow because they require an OS system call. HFT code pre-allocates all memory at startup.
- **Rule 2: Cache Locality**: Designing data structures that fit exactly into the CPU's L1/L2 cache.
- **Rule 3: Branch Prediction**: Writing code to help the CPU predict the "Next step" (If statements are expensive).

## 2. FPGA (Field Programmable Gate Arrays)
FPGAs are pieces of hardware that can be programmed to act like an integrated circuit.
- **Why?**: A CPU has to fetch instructions, decode them, and execute them. An FPGA **is** the hardware.
- The networking signal comes into the FPGA, the trading logic is processed in hardware gates, and the buy/sell signal goes out in **nanoseconds**.

## 3. The Tech Stack for HFT Firms
- **Language**: C++20/23, Rust (gaining ground), or Verilog/VHDL (for FPGAs).
- **Network Stack**: PCIe-based Network Interface Cards (NICs), RDMA (Remote Direct Memory Access).
- **Optimization**: "Tick-to-Trade" profiling using expensive oscilloscopes.

---

## 🏗️ Top HFT / Prop Trading Firms
| Firm | Global Base | Indian Presence |
| :--- | :--- | :--- |
| **Jane Street** | New York | High (ETFs/Options) |
| **Jump Trading** | Chicago | Tech-driven research |
| **Citadel Securities** | Chicago | Massive Market Maker |
| **Tower Research** | New York | Large Indian hiring |
| **Gravity / Quantbox** | India | High-growth Indian Quants |

---
> [!IMPORTANT]
> **Career Tip**: HFT firms don't look for finance people. They look for **International Math Olympiad (IMO)** winners and **Low-Level Systems Engineers**. This is where your tech background is your biggest asset.
