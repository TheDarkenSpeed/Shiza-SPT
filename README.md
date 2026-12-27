# Shiza

[Download Shiza 0.2.5 for SPT 5.0](https://github.com/TheDarkenSpeed/Shiza-SPT/raw/main/dist/Shiza-0.2.5-SPT5.zip) · [Release notes](RELEASE.md)

**SPT 5.0 · Seasonal Character 1.3.x · Public pre-release 0.2.5**

Your PMC speaks automatically in their selected BEAR or USEC voice. Check a magazine, reload or search a body and your character may speak up. The optional **Шиза** trait grants **+5 points**. There is no idle chatter.

## Install

1. Install [Seasonal Character](https://github.com/HomelessGinger/SeasonalCharacter_SPT) 1.3.x and its dependencies first. Close the client and server.
2. Download **Shiza-0.2.5-SPT5.zip** using the link above.
3. Extract both folders into the SPT root, where BepInEx and SPT_Runtime already exist. Merge folders.
4. Start the server and game. Select **Шиза** when creating a character. For an existing PMC, enable **Allow editing** in Seasonal Character and add the trait in the character modifiers screen.
5. In a PMC raid, check a magazine. Speech should play automatically without pressing F1.

Already using 0.2.5? This package uses the same DLL. For an upgrade from a previous test build, back up any edits to Shiza.json. Your actions.json and BepInEx settings are left in place. Keep only one Shiza.dll.

## Choose how your PMC talks

Open **F12 → Shiza** with a compatible configuration manager. Alternatively, close the game after its first launch and edit `BepInEx/config/stepin.shiza.cfg`.

| Setting | Default | What it does |
|---|---|---|
| Actions → Enabled | On | Enables reactions for a PMC with the trait |
| Squad mode | Off | Gives one tactical callout per event and suppresses self-replies. Works solo. Does not command AI |
| Replies | Off | Lets the PMC answer their own line in normal mode |
| Reply delay | 3 s | Time between lines |
| Cooldown | 0 s | Pause after an event. Kills have priority |
| Action chance | 100% each | Adjust individual reactions. Set to zero to disable one |
| Combat → Burst percent | 60% | Squad mode only. Two shots within 1.5 seconds can trigger a shout |
| Burst cooldown | 15 s | Minimum time between burst attempts |
| Kill percent | 100% | Chance to replace a successful squad kill callout with a shout |

For tactical reports without aggressive shouting, set both Combat percentages to zero. A kill within three seconds of a shout uses the regular report. A burst can trigger during target practice, even without an enemy present.

**Action keys** include CheckAmmo, Reload, Grenade, Kill, Damage, Heal, Door, Pickup, Jacket, Container, Corpse, Prone and Quiet.

## Customize normal mode

The DLL includes defaults. For custom lines, copy [actions.example.json](examples/actions.example.json) to `BepInEx/plugins/Shiza/actions.json`. Each action accepts one to four in-game phrase IDs. The first is the opening line. The rest require Replies. Changes load at raid start. Squad mode uses separate built-in callouts.

## Testing and limitations

This is a community test build. Detection depends on SPT and the available game methods. A jacket may count as a container. Health changes can trigger reactions to bleeding or regeneration. Exact wording depends on the voice pack. OnFight with the Combat tag approximates aggressive speech. Exact double-F1 equivalence, AI reactions and co-op compatibility are unverified.

If something fails, check `BepInEx/LogOutput.log` for **Shiza 0.2.5 registered**, **Hooked**, **Action** and **Speaker.Play**. Open an issue with your SPT and Seasonal Character versions, faction, voice, settings, steps and relevant log lines. Remove personal paths and identifiers before posting.

## Remove

Remove the trait from affected characters first. Close the game and server. Remove `BepInEx/plugins/Shiza` and only the Shiza.json files under SeasonalCharacter/defaults and SeasonalCharacter/seasons. Back up custom settings first.

## Credits

Requires [Seasonal Character by HomelessGinger](https://github.com/HomelessGinger/SeasonalCharacter_SPT). Uses the game's installed voice banks. No voice recordings or dependency DLLs are bundled. This repository provides release documentation and configuration examples. The compiled plugin is included in the installation archive under `dist/`.
