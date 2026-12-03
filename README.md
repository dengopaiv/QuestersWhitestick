# The Questers' Whitestick

Play RPG Maker MV and MZ games with a screen reader.

The Questers' Whitestick is a set of plugins for games made with
**RPG Maker MV** and **RPG Maker MZ**, and a Windows program that installs
them. Once installed in a game, the plugins speak dialogue, choices,
menus, battles, maps and on-screen status through **NVDA**. Where speech
would be too slow, for timing bars, rhythm minigames and alerts, they
use short sounds instead.

It exists so blind players do not have to play these games with OCR.
The rule behind every plugin: say what a sighted player can see, no less
and no more.

This is an early release. It works and is played with daily, but expect
rough edges, and please report them.

## Contents

- What it reads
- What you need
- Download and install
- Playing
- Keeping your markers and settings
- Updating
- When something does not work
- Requesting a game
- Licence

## What it reads

- **Text:** message windows with speaker names, choice lists, number
  input, pop-up text, item-received notices, map names, and a history
  of everything spoken that you can browse.
- **Menus and screens:** every cursor move, save slots, title screens,
  equipment comparisons, quest logs, crafting and status screens, and
  any other panel on screen, read when you ask.
- **Battle:** battle logs, action results, party and enemy status,
  battle menus, and damage taken in combat on the map.
- **Exploring:** a list of nearby people, objects and exits that walks
  you to any of them, wall distances in each direction, the tile you
  stand on, footstep sounds, saved position markers, a sound when
  something spots you, and environmental hazards.
- **HUDs:** on-screen gauges and dashboards drawn by common HUD plugins.
- **Minigames:** timing bars, arrow-key sequences, button mashing,
  falling-arrow rhythm games and slot machines, turned into pitched and
  stereo-panned sounds.

The plugins work with many widely used plugin families that games are
built on (VisuStella, Yanfly, MOG, Galv and others). A few plugins are
made for one game's own systems and are installed only into that game.

Not every game will be fully readable. Games that draw text in unusual
ways may leave gaps; tell us about them (see Requesting a game).

## What you need

- **Windows** and **NVDA**.
- A game made with **RPG Maker MV or MZ**. You can tell by its folder:
  it has a `js` folder, or a `www` folder with `js` inside.
  Games made with RPG Maker XP, VX or VX Ace are not supported.
- The **NVDA Controller Client** files. They carry the speech from the
  game to NVDA, and **without them the games do not speak**. They are
  made by NV Access and are not included in this download. Get
  `nvda_VERSION_controllerClient.zip` (VERSION is a number) from
  <https://download.nvaccess.org/releases/stable/>.

## Download and install

1. **Download** `QuestersWhitestick.zip` from the Releases page:
   <https://github.com/dengopaiv/QuestersWhitestick/releases>.
2. **Unzip it** to a folder of your own, for example in Documents. Keep
   everything in the `QuestersWhitestick` folder together: the program
   finds the plugins in the `js` folder next to it.
3. **Add the NVDA files:** make a folder named `nvda-dll` inside the
   `QuestersWhitestick` folder and unzip the Controller Client zip into
   it, as it is. The program finds the right files and copies them into
   every game it updates. If they are missing, a "Games will not speak"
   window opens at the first start, and after every scan or update that
   leaves a game silent. Its buttons open the download page (Alt+D) and
   the folder (Alt+F); Escape closes it.
4. **Start** `QuestersWhitestick.exe`. Windows may warn that the program
   is from an unknown publisher, because it is not signed. If you trust
   the download, choose More info, then Run anyway.
5. **Add your games:** press Add folder (Alt+A) and choose the folder
   that holds your games, or Add game (Alt+G) for a single game. The
   games list reads one sentence per game, for example "Some Game, MZ,
   3 plugins missing".
6. **Install:** close the game if it is running, then press Update
   selected game (Alt+U) or Update all out of date (Alt+O). A preview
   lists every file that will be written and every backup that will be
   made. Nothing changes until you press Install; Escape cancels.

The program uses standard Windows controls, and every action has a
keyboard shortcut. When a scan or an install ends, focus moves to the
status line so the result is read out. It scans your saved games again
each time it starts.

The main window, in Tab order:

| Control | Shortcut |
|---|---|
| Games list | Alt+L |
| Update selected game | Alt+U |
| Update all out of date | Alt+O |
| Details of the selected game | Alt+D |
| Add folder | Alt+A |
| Add game | Alt+G |
| Saved folders and games (see and remove them) | Alt+F |
| Stored player data | Alt+P |
| Scan all | Alt+S |
| Status line | Alt+T |

**Installing by hand** without the program, or on a game the program
cannot change, is described step by step in `INSTALL.md`, in the
downloaded folder.

## Playing

Start NVDA first, then the game. Most reading is automatic: open a menu
and the item under the cursor is spoken.

Commands you ask for use a **leader key**: press **backtick** (`` ` ``,
the key left of 1 on a US keyboard), then a letter within three seconds.
The leader keeps the letters free for the game.

| Keys | What it does |
|---|---|
| R (on its own) | Repeat the last announcement; press again to go further back |
| `` ` `` then M | Read the other panels on screen (status, clock, gold, previews) |
| `` ` `` then C | Copy recent announcements to the clipboard |
| `` ` `` then J | Open the dialogue history |
| `` ` `` then L | List nearby people, objects and exits |
| `` ` `` then N / P | Next / previous category in that list |
| `` ` `` then G | Walk to the selected target |
| `` ` `` then B | Stop walking |
| `` ` `` then T | Repeat the current walk target or list selection |
| `` ` `` then ; | Your position on the map |
| `` ` `` then W | Wall distances in all four directions |
| `` ` `` then an arrow | Look in that direction |
| `` ` `` then I | Describe the tile you are on and around you |
| `` ` `` then K / V | Save a marker / open the marker list |
| `` ` `` then S | Battle status |
| `` ` `` then E | Nearby hostiles and whether they can see you |
| `` ` `` then A | Environmental hazards |
| `` ` `` then H | Read the on-screen HUD |
| `` ` `` then F | Tracked quest |
| `` ` `` then O / Y | Crop information / current tool (farming games) |
| `` ` `` then U | Switch and variable inspector (for troubleshooting) |

Some commands only do something in games that have the matching system.
If a game already uses one of these keys for itself, each key can be
changed per game; `INSTALL.md` explains how.

## Keeping your markers and settings

Your markers and changed settings are kept outside the game, in the
folder `Questers Whitestick data` in your Documents. They are stored at
every scan and every time you start a game the program has updated,
only when something changed; the newest 10 copies per game are kept.
Your saves are never copied or changed.

If you uninstall a game, the data stays. Install the game again, even a
newer version in a differently named folder, and the next update offers
to put your markers and settings back.

Stored player data (Alt+P) lists what is kept and can delete a game's
data; it asks first. The folder is yours: back it up with your
documents. Sharing it shares your markers.

## Updating

1. Download the new `QuestersWhitestick.zip`.
2. Close the program, and replace the `QuestersWhitestick` folder with
   the new one. Move your `nvda-dll` folder across; without it, newly
   updated games will not speak.
3. Start the program and press Update all out of date (Alt+O).

Your saved folders and games, and your stored markers and settings, are
kept outside the program folder, so they survive the replacement.

If a game updates itself, its updater may remove the plugins from the
game's plugin list. The program then shows that game as out of date;
update it again.

## When something does not work

- **Nothing is spoken.** Check that NVDA was running before the game
  started. If the games list says "will not speak: NVDA files missing",
  add the NVDA files (see Download and install), scan again and update
  the game; its details, Alt+D, repeat where to get them.
  When the plugins cannot reach NVDA, the game shows a message and plays
  a warning sound.
- **The leader key does nothing in one game.** The game may use the
  backtick key itself. See `INSTALL.md` for changing keys.
- **Speech is doubled.** Another speech output is running beside NVDA,
  for example a self-voicing add-on for the game.
- **The game shows an error or stops.** Please report it with the
  game's name and what you were doing (see Requesting a game).

`INSTALL.md` in the downloaded folder has more troubleshooting and the
details of every step.

## Requesting a game

To report a problem, or ask for better support for a game, open an
issue: <https://github.com/dengopaiv/QuestersWhitestick/issues>. Say
which game (and where to get it), whether it is MV or MZ, and what is
not read. Please do not attach game files.

## Licence

The Questers' Whitestick is licensed under the **Mozilla Public License
2.0** (the `LICENSE` file). Changes to its files must stay open source
under the same licence; a game may include the plugins, changed or not,
without opening its own code.

The program file includes Python, wxPython and PyInstaller's start-up
code, each under its own licence; see `THIRD-PARTY.md` and the
`licenses` folder in the download. The NVDA Controller Client is
© NV Access, distributed by them under their own licence, and is not
part of this project.

Made by Päiv dengo, written together with Claude by Anthropic.
