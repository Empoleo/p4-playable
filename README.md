# P⁴: Ping Pong Pool Parkour, for Mac

![Pool Pill, a see-through water park tube floating on the sea](pool_pill.jpg)

This is the Mac version. The Windows one is on the [front page](https://github.com/Empoleo/p4-playable). They can play against each other.

## [Download the game for Mac](https://github.com/Empoleo/p4-playable/archive/refs/heads/mac.zip)

You need a Mac with an Apple chip (M1 or newer) and macOS 13 or newer.

1. Unzip it, move **P4** into **Applications** and open it there. The Mac says it can't check the app, because it isn't registered with Apple. Click **Done**.
2. Open **System Settings > Privacy & Security**, scroll down, click **Open Anyway** and confirm.
3. From now on it starts like any other app. If it asks about your local network, click **Allow**: LAN Match needs that.

## Controls

| | Mouse and keyboard | Gamepad |
|---|---|---|
| Move and look | WASD, mouse | Sticks |
| Jump, and again in the air | Space | A |
| Slide, ride walls, climb | Hold Option | Hold B |
| Dash | Shift | LB |
| Swing | Hold left mouse, let go to hit | Hold RT, let go |
| Look at the ball | Hold right mouse | Hold LT |
| Ult, when the ring is full | Q | RB |

A mouse works much better than a trackpad. **Esc** opens the menu. If it runs slowly, pick a lower resolution under Settings there. New to it? Start with **Tutorial**.

## Against a friend

Both of you need the same version of the game. Mac and Windows can play each other. Pick a **username** on the menu's first page, your friend sees it in the match.

**On the same wifi or router**

1. One of you picks **LAN Match**, then **Host a game**, then a map.
2. The other picks **LAN Match** and clicks the game that shows up. If nothing shows up, pick **Type an address** and enter the one the
   host sees.
3. If a Mac finds nobody, look in **System Settings > Privacy & Security > Local Network**: P4 has to be switched on there.

**Over the internet** (new, still a prototype)

1. One of you picks **Online Match**, then **Host on this PC**, then a map, and sends the other one the code. Only give it to friends, it has your IP address in it.
2. The other picks **Online Match**, then **Type a code**.
3. If nobody gets in: turn off a VPN on the hosting side, or let the other one host. Some routers need UDP port 24840 opened by hand.

**Two against two** (new, only over the internet)

1. One of you picks **Online 2v2**, then **Host on this PC**, then a map, and sends the code to up to three friends.
2. The others pick **Online 2v2**, then **Type a code**.
3. The host presses **Start the match** when everybody is in. Bots take the free seats. Every map has its own 2v2 version.

## Updates

When there's a new version, the menu's first page says so. One click, and the game gets what changed and starts again. For that, P4 has to be in **Applications**. A copy from before December 27, 2026 can't do that yet,
download it once more.

Made with [Godot](https://godotengine.org), licenses in [LICENSES.txt](LICENSES.txt).
