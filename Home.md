# They’re Out There, Man! 👽
*A Minecraft: Forge 1.20.1 mod by ExoticMatter*

---

## Overview
**They’re Out There, Man!** (TOTM) introduces mysterious extraterrestrial phenomena to Minecraft — glowing discs in the sky, abduction events, and a growing sense that something is watching.  
The mod focuses on **cinematic encounters**, **smooth vehicle physics**, and **immersive atmosphere** rather than traditional combat.

---

## 🌌 Core Features

### 🛸 The Flying Saucer
- **Rideable UFO entity** that can be piloted like a hybrid between a **boat** and a **helicopter**.
- Smooth hover stabilization above terrain using adaptive height algorithms.
- Supports **formation flight**, allowing multiple saucers to align in dynamic patterns.
- Includes **idle hover**, **ascend/descend control**, and **pilot camera system** with third-person orbit view.
- Custom textures and emissive layers for damage states (normal/damaged).

### 👁️ Abduction Beam
- Projects a **vertical tractor beam** capable of lifting entities or items.
- Controlled via the saucer’s pilot interface.
- Emits custom light and particle effects.
- Integrated with sound and animation events for seamless transitions.

### 🌍 Atmospheric Events
- Random “close encounter” events trigger during nighttime or storm conditions.
- Visual and audio cues (distant hums, flickering lights) hint at saucer presence.
- Ground-level distortions and environmental flicker near abduction zones.

### 🤖 AI & Formation Logic
- Saucers can enter **formation mode**, following a designated leader with configurable offset.
- AI adjusts dynamically for altitude, slope, and terrain obstructions.
- Autonomous idle patrols when not controlled by a player.

### 🧠 Physics & Control System
- Smooth vertical tracking with ground interpolation and hover offset.
- Player input seamlessly mapped to saucer movement vectors.
- Server-authoritative synchronization minimizes rubberbanding and desyncs.
- Includes fallback logic when pilot dismounts (returns to idle hover).

### 🔊 Sound & Visual Design
- Distinct engine hums, abduction beam resonance, and ambient radar pings.
- Custom particle effects (plasma dust, energy fields).
- Emissive texture layers glow dynamically at night or during damage states.

---

## 👨‍🔧 Technical Overview
- Built for **Minecraft Forge 1.20.1 (Java 17)**.  
- Organized under the package `com.exoticmatter.totm`.
- Main registry entries:
  - `ModEntities.java` — handles entity type registration.
  - `FlyingSaucerEntity.java` — base saucer logic.
  - `FlyingSaucerRenderer.java` — client rendering and model alignment.
  - `BeamEntity.java` — abduction/beam visuals.
  - `ClientCameraHandler.java` — orbit camera logic.
- Uses custom **network packets** (`ModNetwork` and `SaucerJumpPacket`) to sync input and effects between client/server.

---

## 🧩 Planned Features
- Ground observer NPCs and panic reactions.
- Saucer weapon modules (EMP pulse, light flash).
- Procedural UFO sightings tracked by server logs.
- Integration with modded dimension biomes.

---

## 📜 Credits
**Lead Developer:** ExoticMatter
**Engine:** Minecraft Forge 47.4.0 (1.20.1)  
**Contributors:** Codex AI, ChatGPT (documentation & logic optimization assistance)

---

## 💾 Repository
[View Source on GitHub →](https://github.com/exoticmattermodding/theyre-out-there-man)

---

