# framework (a copy)

The parts of the [C64 Game Server](https://github.com/mfidder2026/Commodore64_Gameserver)'s
framework that Mijnmol is built with, copied from its `framework/` folder (branch `add-mijnmol`,
commit `91de9a1`). `tools/build.py` and `tools/smoketest.py` use this folder; inside the game
server's repository (`games/mijnmol`) the same tools use the server's own `framework/`.

| Folder | What |
|---|---|
| `c64/lobby` | the standard lobby (cc65) with tables; Mijnmol's settings are in [`../lobby/game.h`](../lobby/game.h) |
| `c64/net/net.s` | the lockstep network code for the C64 Ultimate, RR-Net and WiC64 |
| `c64/packer` | the packer that turns the game image into a self-extracting PRG |
| `tools/c64env.py` | finds VICE, cc65, Kick Assembler and Java (`paths.local.json` in the repository root) |
| `tools/vicemon.py` | drives VICE through its remote monitor (the smoke test) |

Change these files in the game server's repository and copy them here, so both stay the same.
The end-to-end network test (`framework/tools/nettest.py`) builds and starts the game server,
so it runs in the game server's repository:
`cd games/mijnmol && python ../../framework/tools/nettest.py . 300 --players 4 --wic64`.
