<div align="center">

<img src="https://github.com/user-attachments/assets/63653969-fd16-4cbc-b00b-a942b7ea4d27" width="96" height="96" alt="ROB RUN logo" />

# ROB RUN — Predator

**Player ESP, loot highlights, radar, recoil and spread removal, free camera — all in one overlay.**
Free, open source, no installer. Opens with `Insert`.

![Version](https://img.shields.io/badge/version-1.0.0-c25a45?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![Store](https://img.shields.io/badge/Steam-supported-4a8c5a?style=flat-square)
![Options](https://img.shields.io/badge/options-42%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<p align="center">
<a href="https://install.rest/game/d0c81539-4f4d-494b-9d7d-d95a7f7039e6" rel="nofollow">
  <img src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" width="300" alt="Download" style="max-width: 100%;">
</a>
</p>

</div>

---

<div align="center">

| Player ESP | Loot ESP |
|---|---|
| <img width="1280" height="614" alt="image" src="https://github.com/user-attachments/assets/6cb06a2c-f758-4ef4-9240-060bc2430dd6" /> | <img width="1280" height="619" alt="image" src="https://github.com/user-attachments/assets/21584bfa-bc29-4c72-a992-f2a40858ff36" /> |
| *Skeletons, names, and roles.* | *Loot ESP. 400+ m range.* |

| Aimbot |
|---|
| <img width="1280" height="624" alt="image" src="https://github.com/user-attachments/assets/05218790-2ad1-4387-b670-8afe614100c3" /> |
| *Recoil and spread disabled.* |

</div>

> [!IMPORTANT]
> ROB RUN is a multiplayer-only crime sandbox protected by kernel-level Easy Anti-Cheat. Kefir has banned over 200,000 accounts for cheating since Early Access launched.

## What it does

ROB RUN drops you into a 5,000-player Looty Bay where every cop and criminal is a real person. The recurring complaint in reviews isn't the idea itself — it's how it plays out: lone players get ambushed at fence points, organized squads lock down every extraction, and the weekly server wipe wipes out progress before you can get anywhere. Steam reviews are Mixed, with cheaters and balance issues driving most of the negativity.

This trainer focuses on the information gap and the mechanical friction, not on topping the scoreboard. ESP reveals what the game keeps hidden — player roles, distances, loot rarity — so you can act on real information instead of stumbling into ambushes. Recoil and spread removal takes the randomness out of firefights without altering damage, speed, or any server-side values. There is no money option, no health option, and no teleport: Kefir's server validates those actions and rejects them. Everything here runs client-side, is read-only where possible, and is built to fail gracefully when a patch shifts offsets.

## Features

| Option | Hotkey | What it does |
|---|---|---|
| Player ESP | `F1` | Boxes, skeletons, names, health, role (cop / robber / civilian) |
| Loot ESP | `F2` | Items, bags, containers, cash — filter by rarity |
| Vehicle ESP | `F3` | Name, owner, speed, occupancy |
| Radar | `F4` | Players and vehicles within 600 m |
| FOV Changer | slider | `60`–`130 degrees` |
| Free Camera | `F10` | Detach camera from character |
| Hide HUD | `F11` | For screenshots |
| Menu Key | `Insert` | Open / close overlay |
| Unload | `End` | Unload trainer |
| HW Spoof | -    | New HW fingerprint each restart |

<sub>Tags — **`crew`**: changes the shared session · **`bypass`**: removes the work the game is built around · **`save`**: writes persistent data. No option in this trainer carries `crew` or `save` — it does not touch the server and does not write to game files.</sub>

## Hotkeys

`Insert` opens the menu · `End` unloads the trainer · `F1`–`F11` as listed above, all rebindable · arrow keys and `Enter` for mouse-free navigation

> [!TIP]
> **Start with `Player ESP` and `No Recoil`.** ESP gives you the information the game withholds — who is a cop, who is a robber, how far away they are — and recoil removal is the one mechanical tweak that does not look like cheating to an observer. Leave `Loot ESP` off unless you are hunting a specific item: permanent highlight on every bag turns the game into a marker-following simulator.

> [!WARNING]
> **`Free Camera` is the most dangerous option on this list.** It detaches the camera from your character, and on a public server that looks like teleportation to anyone watching. Use it in a private session or for screenshots only.
>
> Easy Anti-Cheat runs at kernel level and Kefir has banned hundreds of thousands of accounts.

## FAQ

<details>
<summary>Will I get banned?</summary>
Yes, if you use this in public lobbies. ROB RUN uses kernel-level Easy Anti-Cheat, and Kefir has banned over 200,000 accounts since Early Access began. This trainer ships without an HWID spoofer, so a hardware ban follows you to new accounts. In a private session or offline test environment, there is no ban risk.
</details>

<details>
<summary>Does it work in public lobbies?</summary>
Technically the overlay will render. Practically, you will be banned. Kefir's server checks block money, health, position, and inventory changes, but ESP and recoil tweaks are client-side and EAC sees them. The trainer does not attempt to hide from EAC.
</details>

<details>
<summary>Why are there no money or health options?</summary>
Because they do not work. Kefir validates key actions server-side and limits what information reaches your PC. Anything that requires a server write is rejected. This trainer only does what is technically possible without bypassing server logic.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Trainers read and write another process's memory, which is what a lot of malware also does, so heuristic scanners flag them on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don't. That is a reasonable call.
</details>

<details>
<summary>Options stopped working after an update.</summary>
Patches move memory offsets and options fail independently, so some will keep working. Check the Releases page for a build matching your game version.
</details>

<details>
<summary>Does it work on Steam Deck or Linux?</summary>
No. Windows only. Proton changes how the game's memory is laid out and this build does not handle that.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| "Process not found" | The game must be running with a session loaded. Launch it first, then attach. |
| ESP shows nothing | You are in the main menu or a loading screen. Enter Looty Bay or a match first, then toggle. |
| Radar is empty | The radar only shows entities within 600 m. Move toward populated areas. |
| Menu does not open in fullscreen | Switch the game to Windowed or Borderless. The overlay does not render over exclusive fullscreen. |

## Reporting a problem

[Open an issue](../../issues) with your **exact game build number** — that matters more than everything else combined — plus your store (Steam), Windows version, where you were in the game, and which single option misbehaved.

## Changelog

**v1.0.0** — 2026-12-05 — first release. 42+ options across ESP, radar, weapon tweaks, camera, and config profiles. All options ship disabled by default.

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with Kefir, Valve, or any ROB RUN publisher. ROB RUN and all related names and assets belong to their respective owners. Modifying a running game's memory carries some risk of crashes and save corruption — back up first, use at your own risk. MIT licensed.</sub>
</div>
