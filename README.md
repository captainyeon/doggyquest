# Lick Quest

Two browser dog games, made with Claude.

- `2d/` – Lick Quest (2D canvas). Open `2d/index.html` in a browser.
- `3d/` – Lick Quest 3D (Three.js r128, bundled as `3d/three.min.js`). Serve the folder, e.g. `cd 3d && python3 -m http.server`, then open http://localhost:8000.

## 3D controls
WASD move · drag to look · Shift run · Space jump · E lick · R bite · B bark · T steal · P poop · G werewolf emote · / cheats (/ggs Cerberus, /awoo Werewolf, /chaos, /heal)

Forms: Dog → Fox → Coyote → Cerberus → Werewolf (final). Chaos ranks evolve you.

## Play online
https://captainyeon.github.io/doggyquest/

## Multiplayer
Peer-to-peer rooms through PeerJS (bundled as `3d/peerjs.min.js`, using the free PeerJS cloud server for matchmaking). Everyone who types the same room code on the start screen plays in the same world. You can also share a link like `https://captainyeon.github.io/doggyquest/3d/?room=mycode`.

## Roadmap
- Unity port (C#) with rigged dog models for higher-end graphics.
