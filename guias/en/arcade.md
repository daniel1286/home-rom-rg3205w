# Arcade

Arcade lets you play your arcade, 8 and 16-bit console, handheld and disc console games with a controller. It's optional: you tick it in the setup wizard and you can uninstall it. Home doesn't come with games or BIOS files, and doesn't say where to get them: only add your own.

## Which systems work

Only systems that run **smoothly** on this screen are included: at full speed for half an hour straight, with no skipped frames, no crackles in the sound and without getting too hot. That's why some systems are here and others aren't.

| System | Files that work | BIOS |
| --- | --- | --- |
| Arcade machines (80s and 90s) | `.zip`, `.7z` (some games also come with a `.chd`) | Some boards need one, with its own name: for example `neogeo.zip` |
| CD console (1994) | `.chd` (the best), `.cue` with its `.bin`, `.pbp`, `.iso`, `.m3u` | Optional: almost everything works without it |
| 8-bit handheld and its colour version | `.gb`, `.gbc` | Optional: it only adds the start-up animation |
| 32-bit handheld (2001) | `.gba` | Optional: very few games need it |
| Colour handheld (1990) | `.gg` | Not needed |
| 8-bit home console (1983 and 1985) | `.nes`, `.sms` | Not needed |
| Card console (1987) | `.pce` | Not needed |
| 16-bit home console (1988 and 1990) | `.md`, `.gen`, `.bin`, `.sfc`, `.smc` | Not needed |

Console games can also come inside a `.zip`. The 2004 disc handheld and the dual-screen one only show up if they have passed the smoothness test on this screen.

**What doesn't work**: 64 and 128-bit consoles, and the 2000 DVD console. They need a processor several times more powerful than this screen's, and the only emulator that runs the 2000 one on Android isn't free software. If you upload one of their discs, Arcade recognises it and tells you; it doesn't keep it.

Some individual games for a system that does work, such as the 3D arcade games of the late 90s, are too heavy: they show up in **To review** with “This game is too heavy for the Askey” and don't open, so you don't get a bad game.

## Upload your games

- **From the [Web panel](panel-web.md)**, on your phone or computer: the **Games** section. Drag the files in; Arcade recognises which system each one is for.
- **By hand**: copy the files to the screen's `Arcade` folder (with `adb push` or a file manager).

Arcade sorts them by itself: one folder per system and, inside it, one per game. Anything it doesn't recognise stays where it is and shows up in **To review** with the reason. It never deletes anything that isn't its own.

Some cases Arcade sorts out by itself:

- **Several discs of one game** (`(Disc 1)`, `(Disc 2)`): it puts them together in their folder and creates the disc list. **Change disc** appears in the pause menu, and progress is the same for all of them.
- **A `.bin` without its `.cue`**: if the disc has a single track, Arcade creates the `.cue`. If it has several, it asks you to upload the `.cue` with the same name, and it joins up by itself.
- **Arcade games from another version**: the sets have to be from the version Arcade's emulators use (FinalBurn Neo, and MAME 2003-Plus, which is 0.78 with its additions). Full sets are recommended, where each `.zip` has everything it needs. If one is missing files, Arcade tells you how many.
- **A variant without its original game**: if the original is already in another game, **Complete** copies over what's missing.

## Play

With the controller: choose the system, choose the game and press **A**. **Keep playing**, at the top, opens the last game where you left off.

With your finger: the first tap chooses the game and shows its details, and the second one opens it. Inside a game, the back gesture opens the pause menu.

The controller's **centre button** (the one with the logo) is Arcade's key. Pressed on its own, it opens the pause menu: resume, save, load, change disc, restart and quit, and in **This game**, the settings for that game only. Held with another button, it does a shortcut without opening the pause menu:

| Shortcut | What it does |
| --- | --- |
| Centre + A | Save to the quick slot |
| Centre + B | Load the quick slot |
| Centre + ← → | Change the quick slot (1 to 4) |
| Centre + R (hold) | Fast forward |
| Centre + L (hold) | Rewind, if it's turned on |
| Centre + Select | Change disc or view |
| Centre + Y | Screenshot, to the game's folder |
| Centre + Start | Quit the game, saving first |

On a controller without a centre button, **Select** works as Arcade's key: **Select + Start** opens the pause menu. If the game itself asks for Select, you'll find it in the pause menu: **Press Select**, or **Insert a coin** for arcade machines.

## Controllers

In Arcade, **Controllers and settings → Controllers and shortcuts → Connect a controller**: put the controller in pairing mode and choose it, without leaving Arcade. The usual Bluetooth controllers work. The first one to connect is player 1, and anyone who joins midway is the next free one. You change the order on the same screen.

No controller? Your phone will do: open the **Web panel** on it, go to **Games** and tap **Open the controller**. Every phone that connects is one more player, up to four. It works best with the phone on its side.

When you connect a controller, the home screen shows **Controller connected · Open Arcade**. It never opens Arcade by itself, and you turn the notice off in **Controllers and settings → Controllers and shortcuts** or in the Web panel.

## Your saves

Everything for a game is in its folder, inside `Arcade`:

- `Guardado`: what the game itself saves from its own menu. It's written as soon as the game saves, so a power cut doesn't lose it.
- `Ranuras`: the four pause menu slots and the automatic one, which is saved when you quit and every 5 minutes. Loading a slot doesn't touch what the game saved.

Saves use the libretro format: they work in other emulators on a computer or phone. A save from another emulator (`.sav` or `.srm`) with the name of a game you have goes into its `Guardado` by itself; if there was already progress, Arcade asks before overwriting it. Copy a game's folder and you take the game with its saves.

In **Web panel → Games** you can download a copy of your saves, for one game or all of them, and put it back whenever you like. Arcade keeps what was there next to it.

If an emulator is updated, a slot made with the previous version may not open: Arcade tells you. What the game itself saves doesn't have that problem.

## BIOS

BIOS files go in the `BIOS` folder of their system. Arcade checks that it's one it knows and tells you what it's for. On most systems they're optional: the emulator has its own. In **Controllers and settings → Games → BIOS and emulators** you can see what each system has.

## Emulators

Arcade uses well-known emulators, built by the libretro project and unchanged. Most are free software. Some (the arcade and 16-bit ones) are **non-commercial**: you can use them for free, but their licence doesn't allow selling them, so they aren't free software. They all come inside Arcade: there's nothing to download. In **Controllers and settings → Emulators** you can see each one with its licence, and in the pause menu, in **This game**, its settings.

## Your privacy

- Arcade doesn't connect to the Internet: no achievements, no accounts, no downloads.
- Only the screen and the devices you linked with the Web panel can see the list of your games.
- While you play, the Voice wake word pauses and comes back when you quit.

## Remove Arcade

It uninstalls like any other app, and no update puts it back. **Your games and saves aren't deleted**: they stay in the `Arcade` folder, and if you install it again everything shows up. To really delete them, use **Delete everything in Arcade** in the Web panel before removing it, or delete the `Arcade` folder.
