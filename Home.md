Welcome to the **Ultimate Lobby System** wiki!

<img width="912" height="95" alt="image" src="https://github.com/user-attachments/assets/3150ea0a-3de9-4de1-917d-4841ebf27fba" />

## What Is Ultimate Lobby System?

**Ultimate Lobby System** is a powerful, server-authoritative lobby framework for Unreal Engine, built for both **single-player** and **multiplayer** games. It is designed to be lightweight, highly optimized, and fully compatible with **Blueprints**, allowing you to create professional AAA-style lobby experiences with minimal setup.

> A complete lobby solution — slots, ready system, queue system, host start flow, and clean UI events.

<br>

[![](https://img.shields.io/badge/DISCORD-5865F2?style=for-the-badge)](https://discord.gg/nkAWDqfMm2)
[![](https://img.shields.io/badge/FAB-black?style=for-the-badge)](https://www.fab.com/tr/sellers/BavGames)
[![](https://img.shields.io/badge/YOUTUBE-red?style=for-the-badge)](https://www.youtube.com/@bavgames_)
[![](https://img.shields.io/badge/INSTAGRAM-orange?style=for-the-badge)](https://www.instagram.com/bavgames_/)
[![](https://img.shields.io/badge/LINKEDIN-blue?style=for-the-badge)](https://www.linkedin.com/in/cehennem-aslan%C4%B1/)

[![](https://markdown-videos-api.jorgenkh.no/youtube/sTHUwwCNs6I?width=520\&height=300\&duration=500)](https://www.youtube.com/watch/sTHUwwCNs6I)

## Technical Details

* **Engine Compatibility:** Unreal Engine 5.0+
* **Platform Support:** Windows (tested), other platforms should work but are untested
* **Network Support:** Fully supported (Server-authoritative, Multiplayer & Single Player)
* **Programming Language:** C++ (with full Blueprint integration)
* **Blueprint Support:** Yes (BlueprintCallable / BlueprintAssignable APIs)
* **Replication:** Yes (Lobby slots, ready states, queue sync, countdown sync, server travel flow)
* **Multiplayer Ready:** Yes (Listen Server & Dedicated Server compatible)

### Core Features

* Fully server-authoritative lobby logic
* Automatic lobby slot assignment system
* Supports **Primary Slot** (host / main player seat)
* Nearest slot selection logic (smart slot distribution)
* Ready / Not Ready system with instant UI update events
* Built-in **No Slot Queue System** (waiting players list)
* FIFO queue logic (auto fills empty slots when someone leaves)
* Automatic queue sync for all clients
* Host Start Game system with countdown support
* Countdown tick replication to all clients (UI friendly)
* Optional fade screen support before server travel
* ServerTravel system with `?listen` support
* Post-login and post-logout message broadcasting
* Kick system support with customizable kick message popup
* Late join safe replication (player info + ready states update correctly)

### Components Included

* `LobbyGameMode`
* `LobbyPlayerController`
* `LobbyPlayerState`
* `LobbyPoint`
* `LobbySubsystem`
* `FWaitingPlayerInfo` (Queue Player Info Struct)

### Intended Use Cases

* Multiplayer lobby systems
* Co-op game lobby screens
* Competitive matchmaking lobbies
* Ready check / pre-game preparation scenes
* Party / room-based systems
* Dedicated server lobby frameworks
* Any game requiring a modern lobby workflow

### Performance

* Event-driven structure (minimal tick usage)
* Low replication cost (only replicates required lobby state)
* No unnecessary RPC spam
* Optimized slot + queue logic

---

Ultimate Lobby System is suitable for both **rapid prototyping** and **production-ready** projects, providing a clean API, reliable replication, and an easy Blueprint-driven UI workflow.

---
