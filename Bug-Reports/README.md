
# Game QA Bug Reports

This folder contains bugs observed during my game testing practice.

## BUG-001 — Tank temporarily floats near obstacles

**Project:** 3D Tank Shooter  
**Engine:** Unity  
**Category:** Gameplay / Physics  
**Severity:** Tentatively Medium  
**Status:** Observed intermittently; not investigated

### Description
When the tank moves at high speed near obstacles, its entire body sometimes rises above the ground and eventually falls back down.

### Preconditions
- Game is running.
- Tank movement is enabled.
- Obstacles are present.
- Tank can reach high speed.

### Steps to Reproduce
1. Launch the game.
2. Move the tank towards an obstacle.
3. Increase its speed.
4. Drive near or into the obstacle.
5. Observe the tank's position relative to the ground.

### Expected Result
The tank should maintain appropriate ground contact.

### Actual Result
The tank sometimes rises above the ground and subsequently falls back down.

### Frequency
Intermittent. Exact reproduction rate not measured.

### Root Cause
Not confirmed. Further investigation is pending.

### Evidence
No screenshots or recordings attached yet.

---

**Testing note:** This report documents an observed behaviour. The underlying cause has not been established.
