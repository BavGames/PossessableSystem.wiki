Welcome to the Possessable System wiki!

<img width="912" height="95" alt="image" src="https://github.com/user-attachments/assets/3150ea0a-3de9-4de1-917d-4841ebf27fba" />

## What Is Possessable System?

**Possessable System** is a high-performance system designed for Unreal Engine and is fully compatible with Blueprints. It delivers AAA-quality control mechanics for both single-player and **multiplayer** games while maintaining exceptionally high performance.

> Control everything with Possessable System, modular, optimized — perfect for any UE project.

<br>

[![](https://img.shields.io/badge/DISCORD-5865F2?style=for-the-badge)](https://discord.gg/nkAWDqfMm2)
[![](https://img.shields.io/badge/FAB-black?style=for-the-badge)](https://www.fab.com/tr/sellers/BavGames)
[![](https://img.shields.io/badge/YOUTUBE-red?style=for-the-badge)](https://www.youtube.com/@bavgames_)
[![](https://img.shields.io/badge/INSTAGRAM-orange?style=for-the-badge)](https://www.instagram.com/bavgames_/)
[![](https://img.shields.io/badge/LINKEDIN-blue?style=for-the-badge)](https://www.linkedin.com/in/cehennem-aslan%C4%B1/)

[![](https://markdown-videos-api.jorgenkh.no/youtube/WS4kIVgAY-w?width=520&height=300&duration=500)](https://www.youtube.com/watch/WS4kIVgAY-w)


## Technical Details

* **Engine Compatibility:** Unreal Engine 5.0 – 5.4+
* **Platform Support:** Windows (tested), other platforms should work but are untested
* **Network Support:** Fully supported (Server-authoritative, Multiplayer & Single Player)
* **Programming Language:** C++ (with full Blueprint integration)
* **Blueprint Support:** Yes (BlueprintCallable / BlueprintAssignable APIs)
* **Replication:** Yes (server-authoritative seat, enter/exit, and possession logic)
* **Multiplayer Ready:** Yes (Listen Server & Dedicated Server compatible)

### Core Features

* Seat-based possessable system (vehicles, mounts, chairs, etc.)
* Supports **Attach Only** and **Pawn Possess** modes
* Deterministic seat indexing using Seat IDs
* Multiple occupants support (driver + passengers)
* Driver seat handling with automatic possess/unpossess
* Client-side prediction for entering seats (no RPC spam)
* Server-authoritative enter/exit validation
* Safe fallback logic for missed animation notifies
* Seat switching at runtime
* Optional animation-driven enter/exit (Montage + Notify based)
* MoveComponentTo based enter/exit transitions
* Exit direction control (Default, Left, Right, Front, Back, or Custom Point)
* Character scaling override per seat
* Seat-based animation, blendspace, and IK support
* Control input forwarding for Attach Only vehicles
* Clean detach and state restoration on exit

### Components Included

* `PossessableComponent`
* `PossessableSeatComponent`
* `CharacterSeatHandler`
* `PossessableControlComponent`
* `PossessablePoint`

### Intended Use Cases

* Vehicles
* Rideable animals
* Turrets
* Chairs / benches
* Multi-seat platforms
* Any attachable or possessable actor

### Performance

* Minimal per-tick cost (event-driven)
* No unnecessary network traffic
* Optimized replication and prediction flow

---

This system is suitable for both **prototyping** and **production-ready** projects, offering a clean API, solid performance, and flexible customization options.

---

