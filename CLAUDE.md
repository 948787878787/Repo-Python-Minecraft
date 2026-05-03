# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A collection of standalone Python scripts for Minecraft: Pi Edition, using the `mcpi` library to control the game world programmatically. Scripts were written around July 2020 as hands-on learning exercises.

## Running Scripts

Each script is self-contained and must be run while a Minecraft: Pi Edition instance (or compatible RaspberryJuice server) is already running and listening on the default localhost port.

```bash
python <script>.py
```

There is no build system, test suite, or dependency file. The only external dependency is `mcpi`:

```bash
pip install mcpi
```

## Code Patterns

Every script follows the same setup:

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()          # connects to localhost:4711
x, y, z = mc.player.getTilePos() # integer coords
```

Common API calls used across scripts:
- `mc.setBlock(x, y, z, blockID)` — place one block
- `mc.setBlocks(x1,y1,z1, x2,y2,z2, blockID)` — fill a region
- `mc.getBlock(x, y, z)` / `mc.getBlockWithData(pos)` — read block
- `mc.events.pollBlockHits()` — detect sword-hits on blocks
- `mc.postToChat(msg)` — send message to in-game chat
- `mc.executeCommand(cmd)` — run a Minecraft slash command
- `mc.player.setPos(x, y, z)` — teleport player

Block IDs are used as raw integers (no named constants). Commonly used IDs in this repo: `0` air, `1` stone, `8` water, `11` lava, `17` log, `19` sponge, `35` wool (data = color 0–15), `57` diamond block, `95` stained glass, `155` quartz, `161` leaves.

## Known Bugs in Existing Files

Several files contain syntax/typo errors and will not run as-is:
- `u9999559595.py` — `y.hut.pos.z` should be `hit.pos.z`
- `untitled9.py` — missing `:` in inner `for`, undefined `j`, `k`, `time`
- `untitled13.py` — `try` block missing `:`
- `untitled14.py` — missing `+` before `message` in `postToChat` call
- `untitled15.py` — `getTilepos()` (lowercase p), `setSing` should be `setSign`
