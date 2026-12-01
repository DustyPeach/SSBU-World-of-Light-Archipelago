# Super Smash Bros. Ultimate – World of Light × Archipelago

> The **World of Light** adventure mode of *Super Smash Bros. Ultimate*, turned into a multiworld randomizer for [Archipelago](https://archipelago.gg).

![Game](https://img.shields.io/badge/game-Smash%20Ultimate%2013.0.5-e60012)
![Emulator](https://img.shields.io/badge/emulator-Ryujinx%20%2F%20Ryubing-1e90ff)
![Archipelago](https://img.shields.io/badge/Archipelago-0.6.7%2B-6a5acd)
![Language](https://img.shields.io/badge/client-French-blue)

Every battle you win in World of Light sends an item to a player in the multiworld (you or someone else). In return, you receive what you need to progress: bridges, vehicles, your fighters… and even your own attacks.

> ℹ️ The client and in-game item names are currently **in French**. This page gives the English meaning of each item and option.

---

## Table of contents
- [What is randomized?](#what-is-randomized)
- [Goal](#goal)
- [YAML options](#yaml-options)
- [Installation](#installation)
- [Playing](#playing)
- [Client commands](#client-commands)
- [FAQ](#faq)
- [Known limitations](#known-limitations)
- [Credits](#credits)

---

## What is randomized?

### Checks (locations)
| Type | Count | When is it sent? |
|---|---|---|
| Fighter battles (statues) | 72 | when you win the battle |
| Boss battles | 16 | when you defeat the boss (Galleom, Giga Bowser, Rathalos, Ganon, Marx, Dracula, Master Hand, Crazy Hand, Galeem, Dharkon…) |
| DLC fighter chests | 12 | `dlc_fighters` option |
| Spirit battles | 502 | `check_mode: tous_les_esprits` option |

That's **up to 602 checks**, all detected **automatically**: the client reads the game's save file after every battle.

### Items
- **Passages** (12): every obstacle on the map. Wooden bridges, rainbow bridge, explosives for boulders, hacking for doors, growth mushrooms and beanstalks, boat, F-Zero machine, bus, train, spaceship and sea crossing. Without the right passage, the path stays blocked.
- **Fighters**: beating a statue **no longer unlocks** the fighter. You have to receive the matching item, and the fighter then joins your roster directly.
- **Moves** (18, `move_shuffle` option): at the start, your character only has jumps, grab and up special. Each "Coup" (move) item unlocks an attack **for every fighter**: jab, tilts, dash attack, smash attacks, aerials, neutral/side/down special, dodge and Final Smash.
- **Filler**: gold, skill points (SP) and snacks.
- **Traps**: they trigger during your battle.

| Trap (in-game name) | Effect |
|---|---|
| Metal Enemy (*Ennemi en métal*) | the opponent turns metal |
| Bob-omb Rain (*Pluie de Bob-ombs*) | 5 Bob-ombs drop at your feet |
| Enemy Pokémon (*Pokémon adverse*) | the opponent gets a Poké Ball |
| Enemy Assist Trophy (*Trophée aide adverse*) | the opponent gets an Assist Trophy |
| Poison Mushroom (*Champignon empoisonné*) | you shrink |
| Sudden Death (*Mort subite*) *(rare)* | you lose your stock, without triggering DeathLink |

### Live delivery
Thanks to the `libap_wol.nro` plugin, items arrive **while you play**:
- gold, SP and snacks arrive instantly;
- passages and fighters arrive as soon as you go back to the main menu and re-enter World of Light (the client reminds you);
- traps and DeathLink deaths apply in your current battle.

---

## Goal

Choose it with the `goal` option:

| Value | Win condition |
|---|---|
| `fin_veritable` *(default)* | true ending: defeat Galeem and Dharkon together in the final battle |
| `galeon` (Galleom), `giga_bowser`, `rathalos`, `ganon`, `max` (Marx), `dracula`, `crea_main` (Master Hand), `de_mainiaque` (Crazy Hand), `kilaire_1er_combat` (Galeem, first fight), `sumbra_1er_combat` (Dharkon, first fight) | defeat that boss and you win right away |
| `tous_les_boss` | defeat every boss above, **then** get the true ending |

Victory is detected and sent automatically.

---

## YAML options

```yaml
name: YourName
game: Super Smash Bros. Ultimate - World of Light

Super Smash Bros. Ultimate - World of Light:
  check_mode: tous_les_esprits   # or "combattants" (only fighters + bosses are checks)
  dlc_fighters: true             # the 12 DLC fighters are items/checks
  death_link: off                # off / stock (lose a stock) / match (lose the battle)
  random_starting_fighter: true  # a random fighter given at the start (Kirby stays available)
  trap_percentage: 20            # share of filler replaced by traps (0 to 100)
  move_shuffle: true             # moves to unlock (forward smash comes early)
  goal: fin_veritable            # see the Goal section
```

| Option | Details |
|---|---|
| `check_mode` | `combattants` ("fighters") gives a short game (~100 checks), `tous_les_esprits` ("all spirits") a long one (~600 checks). Traps only exist in `tous_les_esprits`. |
| `dlc_fighters` | requires the DLC fighters in your game |
| `death_link` | a death received while you're on the map is ignored; the Sudden Death trap never triggers one |
| `random_starting_fighter` | a starting fighter in addition to Kirby |
| `trap_percentage` | 0 = no traps |
| `move_shuffle` | requires the plugin; the lock applies to player 1 in every game mode |
| `goal` | see above |

---

## Installation

### Requirements
- **Ryujinx / Ryubing** (Windows)
- **Super Smash Bros. Ultimate**, update **13.0.5**, dumped from your own copy of the game
- **[ARCropolis](https://github.com/Raytwo/ARCropolis)** and **Skyline** installed in the emulator
- **[Archipelago](https://github.com/ArchipelagoMW/Archipelago/releases) 0.6.7** or newer

### Steps
1. Download the latest version from the [**Releases**](../../releases) tab.
2. **Apworld**: double-click `ssbu_wol.apworld`, or copy it into `Archipelago\custom_worlds\`.
3. **Mod**: copy the `AP_WoL` folder into
   `%APPDATA%\Ryujinx\sdcard\ultimate\mods\`.
4. **Plugin**: copy `libap_wol.nro` into the same folder as `libarcropolis.nro`.
5. Make sure the empty file `legacy_discovery` exists in `ultimate\arcropolis\config\1\0\`.
6. Edit `Joueur.yaml` (player name and options), then generate the game like any other Archipelago game.

> ⚠️ **For each new Archipelago game, put a fresh copy of the `AP_WoL` folder back in**: the client adds the current game's traps to it.

---

## Playing

1. Launch **Smash Ultimate WoL Client** from the Archipelago Launcher and connect to the server.
2. Start the game and begin a **new** World of Light file.
3. Tell the client which save file you're using: `/partie 1` (or 2, 3). Default is file 1.
4. Play! Battles you win are sent automatically, since the game saves after every battle.

> 💡 Without the plugin, the randomizer still works, but items are only delivered the next time you close the game.

---

## Client commands

| Command | Purpose |
|---|---|
| `/etat` | game status summary |
| `/recus` | list of received items |
| `/combattants` | fighters received and delivered |
| `/partie 1\|2\|3` | World of Light save file to deliver fighters to |
| `/appliquer` | deliver pending items right now (game closed) |
| `/manuel <name>` | manually send a check that wasn't detected (fallback) |
| `/victoire` | send victory if it wasn't detected (fallback) |
| `/sauvegarde <path>` | set the path to `system_data.bin` |
| `/mod <path>` | set the path to the mod's map file |
| `/testpiege metal\|bombes\|pokemon` | place a test trap |

---

## FAQ

**Does this touch my save?**
Yes: the client writes to `system_data.bin` to deliver passages, fighters and resources. **Back up that file before you start**, and ideally use a save dedicated to Archipelago.

**I beat a statue but the fighter didn't show up.**
That's expected: the fighter is a multiworld item. The statue gave you a check, and the fighter will arrive when someone finds its item.

**I have no smash attacks, no aerials…**
That's the `move_shuffle` option. You get your moves back over the course of the game. To play normally outside Archipelago, remove `libap_wol.nro`.

**A check wasn't sent.**
Use `/manuel <location name>` in the client.

---

## Known limitations
- The plugin only works with Smash Ultimate **13.0.5**.
- The save-file slots of the DLC fighters are still to be confirmed in-game.
- In World of Light you usually only have one stock, so the `stock` and `match` DeathLink modes often end up the same.
- Don't keep Windows Explorer open in the save folder while you play.
- Only tested on Ryujinx / Ryubing (Windows).
- The client and item names are in French for now.

---

## Credits
- **[Archipelago](https://github.com/ArchipelagoMW/Archipelago)** and its community.
- **Skeletons** for the *World of Light Randomizer* (R18), which the map mod is based on.
- **Lakifume** for the World of Light data.
- **[ARCropolis](https://github.com/Raytwo/ARCropolis)** / **Skyline**, which load the mod and the plugin.
- The Smash Ultimate modding community.

## AI disclosure
This project was built with heavy use of generative AI. See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for details.

## Disclaimer
This is an unofficial fan project. It is not affiliated with or endorsed by Nintendo, Bandai Namco or Sora Ltd. No game files are distributed: you must own your own copy of *Super Smash Bros. Ultimate*.
