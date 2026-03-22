# Flash Crashes: When Algorithms go Rogue

A "Flash Crash" is a modern event where the market falls 5-10% and recovers within minutes. It is caused by **feedback loops** in HFT algorithms (Level 18).

## 1. The May 6, 2010 Flash Crash
- **The Event**: The Dow Jones dropped 1,000 points (9%) in seconds.
- **The Cause**: A large sell order was placed by a human. HFT algorithms saw the selling and panicked. They started selling to each other, creating a "Negative Feedback Loop." Since everyone was selling, there were no buyers, and prices hit ₹0.01 for some stocks.
- **The Recovery**: Algorithms reset, realized the price was wrong, and bought back up. The whole thing took about 20 minutes.

## 2. Navinder Singh Sarao: The "Hound of Hounslow"
A lone trader from his bedroom in London used "Spoofing" (Level 18) to trick HFT algorithms. He placed huge orders and deleted them in milliseconds, making the HFTs think a crash was coming. He was arrested for contributing to the 2010 flash crash.

## 3. The 2012 Knight Capital Disaster
A bad deployment of code (DevOps failure!) caused the firm to lose **$440 Million in 45 minutes**. The algorithm started buying high and selling low repeatedly. The company went bankrupt and was sold within weekends.

---

## 🏛️ Regulation Response: Circuit Breakers
To prevent this, exchanges now use **Circuit Breakers**.
- If a stock or index falls 10% in a day, trading is **halted** for 15-45 minutes.
- This "Cooling period" allows humans to step in and stop the algorithmic madness.

---
> [!IMPORTANT]
> **Key Lesson**: As a systems/software thinker, remember that the financial system is a **Complex Distributed System**. Any bug can have massive real-world consequences. Always have a "Kill Switch."
