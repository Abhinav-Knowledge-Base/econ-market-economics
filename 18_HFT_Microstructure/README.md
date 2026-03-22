# Level 18: HFT & Market Microstructure (The Speed Layer)

High-Frequency Trading (HFT) is where finance becomes a pure engineering problem. It is the practice of using powerful computers to execute a large number of orders at extremely high speeds.

## 📁 Level 18 Contents
1. [Latency & Co-location](./Latency_and_Colocation.md): The Battle for Microseconds.
2. [Market Making & Liquidity](./Market_Making_and_Liquidity.md): How HFTs earn.
3. [Hardware & Tech](./Hardware_and_Tech.md): FPGAs, C++, and System Design.

---

## 🏗️ What is Market Microstructure?
It is the study of **how** an exchange actually matches a buyer and a seller.
- In Level 1, we learned about the "Order Book."
- In Level 18, we look at how that order book is updated **millions of times per second**.

## ⚖️ The Role of HFT
- **Liquidity**: HFTs ensure that whenever you want to sell 1 share, there is a "buyer" ready immediately.
- **Tight Spreads**: Because HFTs compete for every micro-profit, the difference between the Bid and the Ask (the spread) becomes very small, which is good for retail investors.

---
> [!IMPORTANT]
> **Key Concept**: In HFT, being 1 millisecond late is as bad as being 1 hour late. The first one to touch the exchange's matching engine wins the trade.
