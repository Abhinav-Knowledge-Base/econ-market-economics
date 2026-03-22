# Latency & Co-location: Physics in Finance

In HFT, the speed of light is the ultimate limitation. If your server is 1 kilometer further away from the exchange than your competitor's, you have already lost.

## 1. Co-location
To get the fastest possible speed, HFT firms pay the stock exchange (like NSE or NYSE) to place their servers in the **same room** as the exchange's matching engine.
- This reduces the time it takes for a signal to travel down a fiber optic cable.

## 2. Tick-to-Trade Latency
This is the metric that matters. It is the time elapsed from the moment a new "Price Tick" arrives from the exchange to the moment your server sends back a "Trade Order."
- **Standard HFT latency**: Under 10 microseconds (0.00001 seconds).
- **Retail latency**: 100+ milliseconds (10,000x slower).

## 3. Dark Fiber & Microwave Links
HFT firms use microwave towers (which travel through air) because light travels faster through air than through glass fiber. They will literally build towers to get a 0.5ms advantage over a competitor using fiber.

---

## 🧠 Checkpoint: The "Flash Boy" Phenomenon
HFTs can see an order coming in and "Front-run" it by buying the stock on another exchange slightly faster. This led to the creation of **"IEX"** (Investors Exchange) which uses a physical "coil of fiber" to delay all orders equally, making speed irrelevant and protecting institutional investors.

---
> [!TIP]
> **Tech Thought**: As a systems thinker, imagine the networking stack. In HFT, you don't even use standard "TCP/IP" because it's too slow. You use **Kernel Bypass (Solarflare/Mellanox)** to send data directly from the network card to the CPU, skipping the Operating System entirely.
