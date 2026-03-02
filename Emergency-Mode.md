# ⚠️ Emergency Mode (Anti-Lag)

The **Emergency Mode** is an automated state triggered to prevent server crashes during TPS drops.

### Trigger Logic
*   **Activation:** Triggered when TPS hits **15.0** or lower.
*   **Deactivation:** Ends only when TPS stabilizes at **19.5** for a consistent period.

### What happens during Emergency?
To save CPU cycles, the following events are **cancelled** or **frozen**:
1.  **Redstone:** All `BlockRedstoneEvent` have their power set to 0.
2.  **Physics:** Gravity blocks like Sand, Gravel, and Anvils stop falling.
3.  **Fluids:** Water and Lava flow is completely halted.
4.  **Entities:** No new entities can spawn, and explosions (TNT/Creeper) are disabled.
