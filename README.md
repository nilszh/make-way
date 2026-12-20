# Make Way – traffic yields to your siren

A VISE Luau script for VODKA. Turn on your siren and traffic around you reacts as it should: cars ahead
pull aside, oncoming traffic slows down and keeps right, and cross traffic stops at the junction until
you are through.

![Make Way](make-way-cover.png)

<p align="center">
  <a href="https://github.com/nilszh/make-way/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/nilszh/make-way?style=flat-square&color=2b3240&label=release"></a>
  <img alt="GTA VI 1.0.2.1" src="https://img.shields.io/badge/GTA%20VI-1.0.2.1-E81B2C?style=flat-square">
  <a href="https://github.com/letilav0/VISE"><img alt="Built for VISE" src="https://img.shields.io/badge/built%20for-VISE-2160F0?style=flat-square"></a>
  <img alt="One Luau script" src="https://img.shields.io/badge/Luau-one%20script-2b3240?style=flat-square">
  <img alt="Controls: automatic" src="https://img.shields.io/badge/controls-automatic-2b3240?style=flat-square">
  <a href="https://github.com/nilszh/make-way/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/nilszh/make-way?style=flat-square&color=2b3240&label=license"></a>
</p>

**Download:** [latest release](https://github.com/nilszh/make-way/releases/latest) (`Make-Way-v1.0.zip`)

**Found a bug?** [Open an issue](https://github.com/nilszh/make-way/issues/new/choose).

## Features

- **Cars ahead pull aside.** Drivers moving your way steer smoothly to the side away from your line and
  slow down. A car right in front of you moves to the right. Each car keeps its side, so nobody swerves
  back and forth.
- **Oncoming traffic slows and keeps right.** Oncoming drivers move to their own edge of the road and
  slow right down until you have passed.
- **Cross traffic stops (experimental).** Cars about to cut across your path (also at angled junctions and while
  turning) brake to a stop and wait until you are through. Cars already in the junction drive on so
  they do not block you.
- **Range grows with your speed.** Drivers react to about 4 seconds of your travel (30–66 m).
- **Back to normal afterwards.** Once you are past, every driver returns to normal traffic.
- **Small HUD line** while the siren is on: how many vehicles are near, how many make way and how many
  are stopped.
- **On / off with Ctrl + J.** The setting is kept across restarts.
- **Crash guard.** Before a game function is used for the first time, the script notes it. If the game
  ever crashes on that call, the script skips it from then on.

Nothing happens while you stand still or drive without the siren. The script does not change your
wanted level or how the police treat you.

## Requirements

- VODKA with VISE (VISE comes with VODKA: `vise_core.dll` and `vise.ini` in the VODKA folder).
- Luau scripts enabled. By default `vise.ini` has `enable_luau_watch = true`.
- Tested on game build 1.0.2.1.

## Installation

1. Close the game (optional: VISE also loads new scripts while the game is running).
2. Extract the ZIP into your VODKA folder (the one with `vodka.exe`), so the script ends up at
   `vodka-win64\scripts\siren-yield.luau`. Or copy `scripts\siren-yield.luau` there by hand.
3. Start the game through VODKA as usual.
4. Check that it loaded. `vodka-win64\vise.log` should contain the line
   `siren-yield: loaded (Ctrl + J toggles)`.

## Usage

1. Get into any vehicle with a siren and switch the siren on.
2. Drive. Traffic in front of you makes way, and a line on the HUD shows
   `Siren: X vehicles near, Y making way, Z stopped`.
3. Press **Ctrl + J** to switch the script off or on. A short banner (`Make Way ON` / `Make Way OFF`)
   confirms it.

## Settings

All settings are in the `CONFIG` table at the top of `siren-yield.luau`. Save the file and VISE reloads
it right away. The most useful ones:

| Setting | Default | What it does |
| --- | --- | --- |
| `range_time_s` | `4.0` | How far ahead drivers react, in seconds of your travel |
| `range_min_m` / `range_max_m` | `30` / `66` | Limits for that range in metres |
| `side_shift_m` | `2.5` | How far cars ahead move to the side |
| `slow_factor` | `0.6` | Speed of cars ahead while making way (share of their own speed) |
| `always_right` | `false` | `true`: every car ahead moves right instead of away from you |
| `oncoming` | `true` | Oncoming traffic slows and keeps right |
| `oncoming_slow_factor` | `0.3` | Speed of oncoming cars while you pass |
| `cross_stop` | `true` | Cross traffic stops before your path |
| `cross_side_max_m` | `40` | How far to the side a crossing car still stops |
| `cross_stop_max_s` | `8` | Longest stop for a crossing car, in seconds |
| `debug_log` | `false` | `true`: write a status line per scan to `vise.log` (for bug reports) |

## Known limitations

- Only cars with a driver react. Parked and empty cars stay where they are.
- Vehicles and drivers that belong to a mission are left alone, so story missions keep working.
  During a mission, the cars the mission controls will not make way. This protection is new and not
  yet tested in every mission: if a mission breaks while your siren is on, press Ctrl + J to switch
  the script off for that mission and please report which mission it was.
- Cross traffic stopping is experimental. It may not work at every junction yet. To switch it off,
  set `cross_stop = false`. Reports with `debug_log = true` help to improve it.
- The game lists vehicles up to about 50–66 m around you, so cars further away do not react yet.
- At a red light cross traffic is stopped anyway, so the effect shows best at green junctions.

## Uninstall

Delete `scripts\siren-yield.luau` from your VODKA folder, or rename it (for example to
`siren-yield.luau.off`). VISE unloads it right away. `Make-Way-README.md` and `Make-Way-cover.png`
can be deleted too.

## ZIP contents

- `scripts\siren-yield.luau` – the script
- `Make-Way-README.md` – this file
- `Make-Way-cover.png` – cover image

## Troubleshooting

- **Nothing happens:** check that the siren is really on and that you are moving. Check that the script
  is switched on (press Ctrl + J and watch the banner). Look in `vise.log` for lines starting with
  `siren-yield:`. For more detail set `debug_log = true` in `CONFIG`: the script then logs how many
  vehicles it found and moved on every scan.
- **A line like `... crashed the game last time; it stays off`:** the crash guard switched off one game
  function after a crash, so the rest of the script keeps working. Please report the line together
  with your game build.

## Reporting bugs

Please use [GitHub Issues](https://github.com/nilszh/make-way/issues/new/choose). Set
`debug_log = true` in `CONFIG`, reproduce the problem, then attach your `vise.log` and say what happened
(for example which mission, or what kind of junction).

## License

MIT, see [LICENSE](LICENSE).

## Credits

- Built on [VISE](https://github.com/letilav0/VISE) (scripting engine, SDK and native documentation)
  and [VODKA](https://github.com/skuza-oss/vodka).
