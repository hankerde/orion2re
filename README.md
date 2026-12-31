# Orion2 Redone: research skipped technologies

This is a fork of [orion2re/orion2re](https://github.com/orion2re/orion2re), an engine restoration of Master of Orion II. It adds one optional feature: you can go back and research technologies you skipped earlier.

It is an unofficial fork and is not supported by the orion2re project. Please do not report problems with this version there.

## The feature
<table>
  <tr>
    <td>
      <img align="left" width="380" height="383" alt="research_tree_261230" src="https://github.com/user-attachments/assets/22eb68a7-5c38-4d2f-a111-d4f7406c08c8" />
    </td>
    <td>
      In the original game, a race without the Creative trait picks one application per research field. The other applications of that field can no longer be researched. With this fork:

- Completed fields with missing applications appear at the top of the research lists, marked with `*`. Click a category title such as **Physics** to open its list.
- Clicking a missing application asks: *Go back and research X for N RP?*
- By default the cost is the original cost of that field. Optional cost scaling makes it more expensive (see Settings). Only the chosen application is granted, and your normal research progress stays where it is.
- Races with Creative or Uncreative are not affected. AI players do not use the feature.
- With the `treeless` mod, the lists show only the completed fields. Future research stays hidden.
    </td>
  </tr>
</table>

## Install (Windows 64-bit)

You need your own copy of Master of Orion II, for example from GOG or Steam. No original game files are included.

1. Make a **copy** of your game folder, including your savegames.
2. Download the ZIP file from the [Releases](../../releases) page.
3. Extract it into the copy and replace the existing files. This also replaces `data/orion2re.cfg`, so note your own settings first.
4. Start `orion2re.exe`.

Windows may warn you about an unsigned program.

## Settings

The release package contains these lines in `data/orion2re.cfg`:

```
research backtrack_research = true;
research backtrack_cost_scaling = false;
```

- `backtrack_research` turns the feature on or off.
- `backtrack_cost_scaling` (idea by Reddit user reactormonk) multiplies the cost per research field. With one application of the field already owned, the next one costs 2x the original RP, with two owned it costs 3x, and so on. Each field counts separately. Applications gained by trade, spying or conquest also raise the factor.

If you build from source yourself, both default to `false`. Both settings also apply to existing savegames.

## Limitations

- **Single player only.** The settings are not saved with the game and not synchronized between players.
- Tested by hand on Windows 11 with an existing savegame, new game and with the `treeless` as well as `randtech` mod. Cost scaling was tested with the factors 2x and 3x in an existing savegame.
- Not tested: unit tests, multiplayer and getting an application by trade or spying while you are researching it.

## Other changes

A small fix in `src/game/file_io.h` lets MinGW builds pass the startup check for a writable folder.

## Building from source

See the [upstream README](https://github.com/orion2re/orion2re#build). The release package is cross-compiled on Linux with MinGW (preset `mingw-win64-release`).

## AI disclosure

The code changes and this README were written with an AI assistant (Claude). The maintainer of this fork tested the feature in the game but has not reviewed the code.

## License

GPL version 3 or later, like the original project. See [LICENSE](LICENSE). All credit for Orion2 Redone goes to its authors.
