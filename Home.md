# They’re Out There, Man! 👽
*A Minecraft Forge 1.20.1 mod by ExoticMatter*

---

## Overview
**They’re Out There, Man!** (TOTM) introduces mysterious extraterrestrial phenomena to Minecraft — glowing discs in the sky, abduction events, and a growing sense that something is watching.  
The mod focuses on **cinematic encounters**, **smooth vehicle physics**, and **immersive atmosphere** rather than traditional combat.

---

## 🌌 Core Features

### 🛸 The Flying Saucer (Mountable)
- **Rideable UFO entity** that can be piloted like a hybrid between a **boat** and a **helicopter**.
- Smooth hover stabilization above terrain using adaptive height algorithms.
- Supports **formation flight**, allowing multiple saucers to align in dynamic, triangular pattern— such as that of the Phoenix Lights.
- Includes **idle hover**, **ascend/descend control**, and **pilot camera system** with third-person orbit view.

### 👁️ Abduction Beam
- Projects a **vertical abduction beam** capable of lifting entities, players, or items.
- Controlled via a custom keybind.
- Emits custom light and particle effects.
- Integrated with sound and animation events for seamless transitions.

### 🌍 Atmospheric Events
- Random “close encounter” events trigger during nighttime or storm conditions.
- Saucers may crash randomly during thunderstorms. Repairing crashed saucers with Alien Tech will result in a survival-friendly mountable saucer.
- Small chance of being probed during sleep by alien entities.

### ⛏ Archaeology
- Custom Alien face sherd can be found in all archaeology structures.
- Alien Skulls may also be found in all archaeology structures, and may be bartered with Grey Aliens for advanced technology.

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
---

## 🧩 Planned Features
- Ground observer NPCs and panic reactions.
- Saucer weapon modules (EMP pulse, light flash).

---

## 📜 Credits
**Lead Developer:** ExoticMatter

**Engine:** Minecraft Forge 47.4.0 (1.20.1)  

**Contributors:** Codex AI, ChatGPT (documentation & logic optimization assistance)

---

## 💾 Repository
[View Source on GitHub →](https://github.com/exoticmattermodding/theyre-out-there-man)

---

