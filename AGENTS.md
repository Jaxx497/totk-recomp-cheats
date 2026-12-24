# AGENTS.md

Notes for coding agents (and people) writing cheats for [totk-pc-recomp](https://github.com/valentderah/totk-pc-recomp).

## The one rule that differs from emulators

The recomp turns the game's ARM64 code into a native executable. Game code cannot be patched while it runs, so an
instruction cheat is **compiled into the game** on the next start, and the in-game menu switches it on and off.

**Every cheat must work toggled in real time.** Switching it on or off mid-game has to take effect without a restart or
reload.

- Hook code that runs every time the value is used (per frame, per hit, per shot).
- Do not hook setup code that runs once when an object is created. It looks right after a restart and does nothing when
  toggled. An early version of Reduced Knockback made this mistake.
- A data cheat that writes memory does not undo itself when switched off. Write the old value back, or pick a code cheat.
- One-shot actions (set the clock, refill items) should fire once per switch-on, then leave the game alone.

## Files and versions

| Game | File name (build ID) | Null dummy used here | Cave area used here |
|---|---|---|---|
| 1.4.3 | `277178B7DBA1B6D4.txt` | `main+0x2BB9C00` | `main+0x2BB9C00` onward |
| 1.2.1 | `9B4E43650501A4D4.txt` | `main+0x2B19C00` | `main+0x2B19C00` onward |

The recomp loads `mods/<folder>/cheats/<build ID>.txt` and nothing else. Addresses are offsets into `main`. An address
from one version means nothing in the other: find each site again by matching instructions and check what it does.

## Format

Atmosphere cheat syntax. A code patch line is `040A0000 <offset> <instruction word>`.

```
[Run Speed]                 <- bare line: heading of a one-row group
[Run Speed (2x)]            <- the prefix must match the heading exactly
040A0000 ........ ........
[Run Speed (3x)]
...
```

The recomp remembers each switch by a hash of `<mod folder>/<cheat name>`. Renaming a cheat or the folder resets it.

## What the converter accepts

`build-kit/tools/cheats.py` in the recomp classifies each cheat:

| Kind | Meaning |
|---|---|
| `code` | Instruction writes. Compiled in, toggled from the menu. |
| `key` | Instruction writes applied while buttons are held. |
| `master` | A `{...}` cheat with instruction writes. Always on. |
| `data` | No instruction writes. Runs in the cheat VM every frame, no rebuild. |
| `unsupported` | Rejected, with the reason. |

Code caves work by inlining. A `bl` at the hook site to words you write in empty space after `.text` is replaced by the
cave body, up to its `ret`. So:

- At most **64 instructions** per cave.
- **No branches, calls or pc-relative instructions** inside it. Use `csel`, `madd` and bit tricks.
- The body replaces the hooked instruction, so **redo that instruction yourself**.
- The result must write CPU flags exactly as the original instruction did. A stray `cmp` gets the cheat rejected. For an
  equality test without flags use `eor`, `clz`, `lsr #5`.
- A hooked `bl` cannot be kept, because the cave cannot call. Pick another site.
- Only use registers that are dead at the hook. Check this; do not assume.
- Caves are converted per cheat, so two cheats may reuse the same cave address. Hooks inside one cheat may not overlap.
  This would not work on real hardware.

A bad pointer read crashes the game. Guard each step of a chain by substituting a zeroed dummy for null:

```
clz  x12, x11
lsr  x12, x12, #6        // 1 if x11 == 0
madd x11, x12, x17, x11  // x17 = address of zeroed dummy
ldr  x11, [x11, #0x28]
```

## Affect Link only

Most gameplay functions serve every actor. Check the actor before changing anything, or hook a class only the player uses.

| | 1.4.3 | 1.2.1 |
|---|---|---|
| Player base pointer | `main+0x3969918` | `main+0x4638B40` |

- Link's actor: `[[[base]]+0x28]+0x40`
- Player component: `pc = [[actor+0x228]+0x3A8]`
- Current action name (ASCII, both versions): `pc+0x174`, for example `Move`, `CutS1`, `ChargeAttack`, `DamageL`

## Checking a file

Run the converter's classifier before launching. It needs your own dumped game files and the recomp's `build-kit`.

```python
import sys
from pathlib import Path
sys.path.insert(0, 'build-kit/tools')
import cheats as C

main = C.Main(Path('exefs/main'))
text = Path('mods/totk_recomp_cheats/cheats/277178B7DBA1B6D4.txt').read_text(encoding='utf-8-sig')
for c in C.parse(text, 'totk_recomp_cheats'):
    C.classify(main, c)
    if c.kind == 'unsupported':
        print(c.name, c.note)
```

Run it with `python -B`. `C.Main(...).image` is the decompressed `main`; `capstone` disassembles it and
`keystone-engine` assembles your replacement words. Test each `040A0000` word by disassembling it again.

Passing this check means the cheat converts. It does not mean it works. Test it in game, including switching it **off**.

## Looking at the running game

This repository ships no probe tool. These are the techniques that worked.

- A guest address is the host address: `main+X` is at `0x7000000000 + X` in the running process.
- Recompiled functions are named `f_70XXXXXXXX` (their guest address) in `build-cache/work/build/totk.map`.
- Reading memory (`ReadProcessMemory`) is harmless. Polling the action name is often all you need.
- Hardware breakpoints (four data or execute slots, via the Windows debug API) show who reads or writes a value. A write
  watch on a state flag is usually the fastest way to find the code that matters.
- Disarm and drain before detaching. Killing a debugger mid-watch crashes the game.
- Do not watch hot functions. Something called thousands of times a second will stall the game and fill your hit limit
  before anything interesting happens.
- Keep a watch to 90 seconds or less. Confirm it is armed before asking the player to do something.

## Working with the player

- Say what has been tested in game and what has only passed the converter. Keep the two apart.
- Ask for one specific action per test ("take a heavy hit"), and record what the game did instead of relying on memory.
- Tell them when a change needs a rebuild, and never launch or replace the game while a rebuild is running.
- Keep both version files, their cheat names and their order the same, and give every cheat a line in the README.
