# Lick Quest

Two browser dog games, made with Claude.

- `2d/` – Lick Quest (2D canvas). Open `2d/index.html` in a browser.
- `3d/` – Lick Quest 3D (Three.js r128, bundled as `3d/three.min.js`). Serve the folder, e.g. `cd 3d && python3 -m http.server`, then open http://localhost:8000.

## 3D controls
Click the game to grab the mouse for mouse look (Esc frees it). Press H in game for the full controls screen and Tab for the menu (kennel, trophies, mouse sensitivity, cheats).

- Move: WASD, mouse to look, Space jump, Shift hold to run or tap to dodge roll, Q hold to leash swing
- Fight and play: left click bite, right click or E lick and interact, F steal, 1-5 abilities
- Wheels and modes: hold Z for the trick wheel (poop, zoomies, flop, bark, howl, tag), hold T for quick chat, X for warp mode

Forms: Dog → Fox → Coyote → Cerberus → Werewolf (final). Chaos ranks evolve you.

Hunting: bite (R) mice, rabbits, squirrels, ducks, chickens, angry geese, raccoons and badgers. Big ones fight back. Eating fills hunger, heals, gives XP and chains into combos. Levels raise bite, speed, stamina, max health and swimming.

Abilities (unlock by level): H Sprint (Lv2), N Sniff (Lv3), K Power Bite (Lv4), B Scare Bark (Lv5), U Rage (Lv7). They cost stamina and have cooldowns.

Kennel (O): Golden Retriever, Beagle (Lv3), Greyhound (Lv5), Corgi (x5 hunt combo), Husky (Lv8), Rottweiler (Lv10), each with its own stats and perk.

World: the park plus a river, beach and ocean, farm, forest, abandoned lot and the town. Each new area you find gives a bonus. Farm has pigs and chickens, the forest has deer and boars, the beach has crabs and gulls, the ruins have rats.

Events: golden critters (x5 rewards), buried treasure (dig with E), the Big Boar boss (dodge its charge, bite it while it's dizzy), rain and heat waves. 12 golden bones are hidden around the map.

Scoring: high score, 3 daily challenges, 14 achievements. L opens Trophies.

Warp mode (Y): left-click a floor or wall for a green warp, right-click for a purple one ([ and ] stand them up ahead of you). You can see through each warp to the other side. Walk into a wall warp, or step onto a floor warp to pop out of the other one. Friends' warps get their own colors and work for everyone.

Downtown: a block of tall buildings north of the park. Hold Q to shoot a leash onto a building and swing, W/S to reel in or out, A/D to steer, and let go to fling yourself. You can land on rooftops.

Big City: a huge grid of towers and avenues south of town, with a canal and three bridges whose decks hang over land, so you can warp between the ground and the underside of a bridge for an endless fall. Skulkers and Thornbacks prowl the streets: watch for their wind-up, roll through the attack, then bite while they recover. Colossal Cerberus sleeps in the plaza in the south-east. Wake it, leash-swing onto it and bite the three glowing napes. It flattens any building it walks into, and the city rebuilds later.

Old: Hold Q to shoot a leash onto a building and swing, W/S to reel in or out, A/D to steer, and let go to fling yourself. You can land on rooftops.

Multiplayer extras: X tag, 1-4 quick chat, E next to a friend (lick, butt sniff, cheek rub, play bow), Z zoomies, V flop.

## Play online
https://captainyeon.github.io/doggyquest/

## Multiplayer
Peer-to-peer rooms through PeerJS (bundled as `3d/peerjs.min.js`, using the free PeerJS cloud server for matchmaking). Everyone who types the same room code on the start screen plays in the same world. You can also share a link like `https://captainyeon.github.io/doggyquest/3d/?room=mycode`.

## Roadmap
- Unity port (C#) with rigged dog models for higher-end graphics.
