# Consumption Analysis

The plugin runs a background task every hour (72,000 ticks) to find the **Top Consumer**.

### The Scoring System
The "Culprit" is chosen based on a score calculated around each player:
*   **Entities:** Nearby entities (80 block radius) have a **2.0x weight**.
*   **Redstone:** Active powered components (32 block radius) have a **10.0x weight**.

**Note:** The player with the highest combined score is reported to the staff and Discord as the primary source of lag.
