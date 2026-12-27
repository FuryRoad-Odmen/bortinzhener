![Flight Engineer](banner.png)

# Flight Engineer

A voice engineer for your ship in Star Citizen. Hold a button, say an order, and he carries it out, answers out loud and watches the ship on his own. Free.

**[Download](https://github.com/FuryRoad-Odmen/bortinzhener/releases/latest)** · [What's new](https://github.com/FuryRoad-Odmen/bortinzhener/releases) · [Getting started](#getting-started)

![The overlay next to the game's own cards](ingame.png)

*A composite: the two cards on the left belong to the game, the rest is ours.*

## What he does

**Listens.** Over 80 voice orders: landing gear, shields, engines, doors, jumps, modes. Any of them can get your own phrase.

**Keeps watch.** Hull, shields, fuel, health, water, oxygen. In a fight he names the shield that is failing, on a contract he follows the objectives, and before a jump ends he calls you back to your seat.

**Remembers.** Your usual fuel at takeoff, your landings, the places you keep coming back to. He guesses how much fuel a jump will take, then owns up if he was wrong.

**Has a character.** You set his humor, honesty and talkativeness, from dry reports to dark jokes. Thousands of lines, so he rarely repeats himself.

**Shows.** An [overlay](#overlay) in the style of your helmet: shard, server, ping, frames, processor, graphics card.

**Runs on your PC.** Your voice and your telemetry never leave it. No cloud, no account, no subscription. [More about your data](#your-data) and [the rules he keeps](#by-the-rules).

English and Ukrainian, switched in the window.

## Getting started

1. Download and run the [installer](https://github.com/FuryRoad-Odmen/bortinzhener/releases/latest). If Windows warns about an unknown publisher, choose "More info", then "Run anyway".
2. In the game open Options, the Comms, FOIP, VR & Head Tracking section:
   - Game Telemetry: **Yes**
   - Local Services Access: **Local Only**
   - Game Telemetry Actions: **Yes**
   - Game Telemetry Debug Info: **Yes**, if you want to see the server, ping and frames
3. Copy the **Game Telemetry Passphrase** from the same place, paste it into the Flight Engineer window and press Save.
4. Take the controls. The talk button is Right Ctrl. You can change it to another key, a mouse or joystick button, or a combination.

At the first start he downloads his English voice (400 MB). Until it arrives he stays silent, and the window shows the progress.

<img src="window.png" width="420" alt="The program window">

## Orders

Hold the button, say one order, let go. The bare name works too: "engines", "lights" or "gear" switches it to the opposite.

The most useful: **Prepare the ship** · **Takeoff** · **Gear up** · **Start the jump** · **Report** · **Where are we?** · **What do you see?** · **Tell me a joke**

<details>
<summary><b>All orders</b></summary>

| About | What to say |
|---|---|
| **Questions** | Report · How much fuel? · Shield status · Water · How am I? · My health · What do you see? · Where are we? · Where are we going? · How much longer? · What's the contract? · What can you do? · Your settings · Day summary |
| **Ship** | Prepare the ship · Power on · Power off · Engines on · Engines off · Shields on · Shields off · Weapons on · Weapons off · Lights on · Lights off · Open the doors · Close the doors · Lock the doors · Unlock the doors · Transform |
| **Takeoff and landing** | Gear down · Gear up · VTOL on · VTOL off · Call the tower · Request a hangar · Takeoff · Request docking · Request the loading area |
| **Flight** | Cruise on · Cruise off · Decoupled on · Decoupled off · Go decoupled · Recouple · G-safe on · G-safe off · Gravity compensation on · Gravity compensation off · Collision protection on · Collision protection off · Limiter fifty · Faster · Slower · Limiter on · Limiter off |
| **Jump** | Quantum mode · Start the jump · Stop the jump |
| **Modes** | Navigation mode · Combat mode · Flight mode · Weapons mode · Scanning mode · Mining mode · Salvage mode · Refueling mode |
| **Scanner, comms, turrets** | Scan · Radar ping · Hail the target · First turret · Second turret · Third turret |
| **Pilot** | Map · mobiGlas · Inventory · Helmet · Flashlight · Wipe the visor · Night vision on · Night vision off · Wave · Salute · Dance · Clap · Cheer · Laugh · Sit down · Chicken · Whistle · Nod |
| **Vitals** | Track hunger · Track thirst · Track my health · Stop tracking hunger · Stop tracking thirst · Stop tracking my health · Hunger threshold fifty · Thirst threshold forty · Health threshold seventy · What are you tracking? |
| **Tracking the ship** | Track the hull · Stop tracking the hull · Hull threshold seventy · Track the fuel · Stop tracking the fuel · Fuel threshold forty · Track the shields · Stop tracking the shields · Shield threshold thirty · Track the boost · Stop tracking the boost · Track the decoys · Stop tracking the decoys · Track G-forces · Stop tracking G-forces · Track the ship · Stop tracking the ship |
| **The engineer himself** | Volume forty · Louder · Quieter · Humor fifty · More humor · Less humor · Honesty ninety · More honesty · Less honesty · What's your trust level? · Rate my flying · Tell me a joke · Another one · Jokes on · Jokes off · Yes · No · Talk more · Talk less |

He also knows how pilots usually say it: "go nav", "SCM", "flight assist off", "speed fifty", "ramp down", "damage report".

Orders work only while the game is in front. If your ship has no such thing, he says so.

Cruise switches decoupled mode off first, because the two do not work together.

He checks the jump: he waits until the ship really goes. If it does not, he tells you why: still calibrating, no target, the wrong mode, a drive that is cooling down, or something in the way.

</details>

<details>
<summary><b>Your own phrases</b></summary>

<img src="commands.png" width="420" alt="The Commands tab">

In the Commands tab press the pencil next to the row you want. The standard phrase is already in the field:

- **Add:** type yours after a comma. All of them will work.
- **Replace:** erase the standard one and type your own.
- **He mishears it:** hold "Say it" and say the phrase. The field gets what he heard.

Updates keep your phrases.

</details>

## What he says on his own

He speaks up when it matters: a missile, a failed shield, a wound, oxygen, forgotten landing gear, the end of a jump, a new objective, a different jurisdiction. Urgent things are short and never a joke. How much he talks is up to you, in the Character tab.

<details>
<summary><b>The full list</b></summary>

| When | What you hear |
|---|---|
| **You take the controls** | Panel ready, and which ship you moved to |
| **Another seat** | He knows when you are a gunner or crew, and keeps pilot advice to himself |
| **Jump** | Quantum drive ready, jump started, 15 seconds left, arrived or interrupted. If you left the seat: how long until you must be back |
| **Atmosphere** | Entering and leaving it |
| **Landing** | Reminds you of the gear when you descend below 60 meters over a planet without it |
| **Combat** | Missile! Which shield is failing and how much is left. The hull every 5 percent. A summary when it has been quiet for five minutes |
| **Contract** | A new contract, its client and objective. What comes next. 15 and 5 minutes before the deadline |
| **Trouble** | Power, engines, cooling, quantum drive, radar or weapons down, and why the shields are not coming back |
| **Your health** | Wounds, oxygen, body temperature, drugs in your blood, water and food |
| **Fuel** | Less than 10 percent of hydrogen or quantum fuel, and how many minutes it will last |
| **Quiet moments** | Arrivals, money, landings and jumps of the day, a remark about how you fly |

After you die he stays silent until you are back.

</details>

<details>
<summary><b>Ship gauges and character</b></summary>

<img src="ship.png" width="420" alt="The Ship tab"> <img src="character.png" width="420" alt="The Character tab">

Each gauge has its own threshold and switch, by hand or by voice. When a gauge drops fast he says only the last number, not every step on the way. Critical news about the hull, shields, fuel and health always gets through.

</details>

## Overlay

<img src="hud.png" width="420" align="right" alt="The Overlay tab">

- **You choose what is there.** Nine cards and a shard strip.
- **Thresholds.** Every gauge has a slider: past it, the card turns yellow. For example, ping above 60 ms or frames below 60.
- **When needed.** A card appears when its gauge turns yellow and fades away when all is well.
- **Where you want it.** In editing mode drag it, or pull an edge to resize it. Outside editing, clicks go to the game.
- **Like the game's own instruments.** At the side it is turned slightly towards you, in the middle it stands straight.
- **You see who is talking.** The voice card moves differently when he listens, talks, jokes or warns you.

The game must run in a borderless window.

<br clear="right">

## Network and hardware

<img src="net.png" width="420" align="right" alt="The Network tab">

See what is slow: the server, the network or your PC.

- **Shard.** The current and the previous one, so after a crash you know whether you are back where you were. Name a shard, and the name returns with it.
- **Server and ping** over the last minute.
- **Processor and graphics card** load, clock and heat.
- **Game priority.** Windows will start the game at high priority, as [RSI support suggests](https://support.robertsspaceindustries.com/hc/en-us/articles/4412276152343-Easy-Anti-Cheat-Troubleshooting). It asks once, works from the next start of the game, and can be switched off.

<br clear="right">

## What you need

- Windows 10 or 11, 64-bit, 2 GB of disk space, about 1 GB of memory. The glass window needs Windows 11 with transparency effects.
- With an NVIDIA card of 8 GB or more he understands you almost at once. For that he downloads the NVIDIA library once (553 MB, 2.8 GB of disk space in total) and uses about half a gigabyte of video memory.
- Without one he works on the processor, and an order takes a second or two. If the game stutters, choose "Processor" in the window.

## Your data

- Speech is recognized on your PC. Neither sound nor game data is sent anywhere.
- He listens only while you hold the button. After an order the microphone stays open for two more minutes, so that the next one does not lose its first word: only the last third of a second is kept, in memory, and never written down. With a Bluetooth headset it closes at once.
- Ship data comes from the game's official telemetry, and orders go through its official actions. He presses no keys, changes no game files and never does anything on the ship by himself.
- The program goes online for three things: updates from GitHub, the English voice from Hugging Face, and the NVIDIA library.
- The passphrase is kept in the Windows credential store. He never asks for your game password.
- With Debug on in the Commands tab, he writes the phrases and game names he did not understand to files on your PC. It is off by default.
- His memory of your flights and a list of the telemetry fields the game provides are kept on your PC, in `%LOCALAPPDATA%\Bortinzhener\engineer\.state`. Nothing from there is sent.
- To delete it all, uninstall the program and answer Yes when it asks about settings and the passphrase.

## By the rules

Roberts Space Industries publishes [terms for tools that connect to the game](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE). This is how Flight Engineer keeps them:

| The terms ask | How it works here |
|---|---|
| **Use the official interface** | Ship data and orders go only through the game's telemetry. No simulated key presses, no reading of the game's memory or log files, no changed game files |
| **The player controls each action** | You hold the button and say the order. One order is one action, with one exception: "Cruise on" switches decoupled mode off first |
| **Telemetry never triggers an action** | When he notices something, he talks. He does not touch the ship |
| **No automated play** | No macros, no chains of orders. Ejecting, the emergency exit, self-destruct and dumping volatile cargo are blocked in the code |
| **Telemetry stays with the player** | It is processed and kept on your PC only |
| **Free, with every feature** | No paid version, no subscription, nothing locked |
| **Say what it does before installing** | The installer shows what he does, his limits and what happens to your data |

We follow these terms on our own. RSI has not reviewed or approved the program.

## The voice

The voice is computer generated and does not belong to any real person. His lines are written in advance, so nothing is invented on the fly. He may joke or flatter you if you set him to, but numbers and warnings are always true.

## Questions and bugs

Write in [Issues](https://github.com/FuryRoad-Odmen/bortinzhener/issues): what you said and what he did. Never post your passphrase.

---

An independent project, neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Star Citizen belongs to Cloud Imperium Games. Inside are Whisper, Silero, Supertonic and the Star Citizen SDK, with their licences in the `licenses` folder of the program.
