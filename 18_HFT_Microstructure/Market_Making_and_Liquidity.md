# Market Making & Liquidity: The HFT Business Model

HFT firms aren't usually "investing" in the traditional sense. They are providing a service: **Liquidity**.

## 1. How They Earn (The Spread)
- **Bid**: ₹100.00 | **Ask**: ₹100.05
- The HFT firm places an order to buy at ₹100.00 and sell at ₹100.05.
- If someone sells to them and someone else buys from them, the HFT earns the **₹0.05 spread**.
- They do this millions of times a day.

## 2. Market Making Strategies
- **Passive Liquidity**: Always keeping orders on both sides of the book.
- **Statistical Arbitrage**: Finding tiny price differences between highly correlated assets (e.g., NIFTY Futures vs. NIFTY ETF).
- **Cross-Exchange Arbitrage**: If Reliance is ₹3,000 on NSE and ₹3,000.05 on BSE, an HFT will buy on NSE and sell on BSE in microseconds.

## 3. Risks of HFT
- **Adverse Selection (Toxic Flow)**: If the market is moving too fast for the HFT to update its prices, it might buy just before the price crashes.
- **System Failure**: A bug in the code can cause the firm to lose its entire capital in minutes (e.g., Knight Capital Group).

---

## 📜 Order Types Detail
- **Iceberg Orders**: Hiding a large 10,000 share order by only showing 100 shares at a time.
- **IOC (Immediate or Cancel)**: Check if the trade is possible *now*; if not, cancel.
- **Fill or Kill**: Execute the entire order immediately or kill it.

---
## 🧠 Checkpoint: Market Microstructure and the 2008 GFC
HFT didn't cause the 2008 crisis (that was debt - Level 4), but HFT did change how the recovery looked. By 2010, the speed was so high that it contributed to the **2010 Flash Crash**, where the DOW Jones dropped 1,000 points and recovered in minutes because all HFT "liquidity" vanished at once.
