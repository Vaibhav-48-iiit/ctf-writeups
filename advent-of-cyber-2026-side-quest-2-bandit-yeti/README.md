# TryHackMe — Advent of Cyber 2026: Side Quest 2

## The Bandit Yeti

**Category:** Forensics / Reverse Engineering / Misc  
**Flag format:** `ABC-DEFGH`  
**Flag (spoiler):** `BCA-BGHCD`

> **Spoiler warning:** This write-up includes the complete solution and flag.

## Overview

The challenge provides a single MP4 file (`challenge-1794812965658.mp4`, approximately 9.4 MB) and no target machine. At first glance, it plays a 46-second video of the Bandit Yeti reciting a poem. Hidden inside a trailing MP4 `free` box is an x86-64 ELF binary payload and a 64-byte ELF header. Overwriting the first 64 bytes of the MP4 turns the video into a working Linux executable that runs a terminal Sokoban game. Its unique winning state reveals the flag.

## Step 1: Initial Triage and MP4 Structure

Checking the file type and media streams shows a standard 1920×1080 H.264 video with stereo AAC audio and no hidden tracks or chapters:

```bash
file challenge-1794812965658.mp4
ffprobe -v error -show_format -show_streams -show_chapters challenge-1794812965658.mp4
```

Inspecting the top-level MP4 atom/box layout reveals an unusually large `free` box appended at the end of the file:

```python
import os
import struct

path = "challenge-1794812965658.mp4"
size = os.path.getsize(path)
with open(path, "rb") as f:
    pos = 0
    while pos < size:
        f.seek(pos)
        box_size, box_type = struct.unpack(">I4s", f.read(8))
        print(f"{box_type.decode():4s} offset={pos} size={box_size}")
        pos += box_size
```

Output:

```text
ftyp offset=0 size=32
moov offset=32 size=36417
free offset=36449 size=8
mdat offset=36457 size=9809438
free offset=9845895 size=7487
```

Video players ignore `free` boxes, making the 7,487-byte trailing atom the primary place to inspect.

## Step 2: Extracting the Clue

Dumping printable strings from the end of the file exposes a second poem and a 128-character hex string:

```bash
strings challenge-1794812965658.mp4 | tail -n 30
```

The poem reads:

> A video I leave for the fools who ascend,  
> but films become fangs when the first bytes you bend.  
> Strike the head from the reel, sixty-four runes overwrite,  
> and the elf beneath wakes to greet you tonight.

The hex string is:

```text
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

`7f454c46` is the ELF magic header (`\x7fELF`). The 128 hex characters represent 64 bytes (`0x40`), the exact size of an ELF64 header. The clue “Strike the head from the reel, sixty-four runes overwrite” instructs us to overwrite the MP4's first 64 bytes with these bytes.

## Step 3: Patching the Polyglot into an ELF Executable

Copy the MP4 and overwrite its first 64 bytes without truncating the rest of the file:

```bash
cp challenge-1794812965658.mp4 yeti_game

echo "7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000" \
  | xxd -r -p \
  | dd of=yeti_game bs=1 count=64 conv=notrunc

chmod +x yeti_game
file yeti_game
readelf -h -l yeti_game
```

`readelf` confirms how the polyglot works:

- 64-bit, statically linked x86-64 ELF executable with no section header.
- Program header offset: `9846238` (`0x963dde`), inside the trailing `free` box.
- The LOAD segment maps the entire file (`0x9659c6` bytes) into memory at `0x400000` with read/execute permissions.
- Entry point: `0xd63e16` (file offset `0x963e16`), immediately following the 56-byte program header.

## Step 4: Solving the Hidden Sokoban Game

Running `./yeti_game` opens an interactive terminal Sokoban puzzle. Controls are `wasd` to move, `u` or `z` to undo, `r` to reset, and `q` to quit.

Initial board:

```text
############
##BCD#FGHIJ#
#  #      ##
# b c#d##a #
# #        #
#   #@ #####
############
```

The game displays two rules. They are XOR-obfuscated in the binary with key `(0x6d * i + 0x5a) & 0xff`. The 76×28 map at offset `0x965176` is XORed with `(11 * x + 29 * y + 0x37) & 0xff`.

The rules are:

- Push crates A, B, C, and D onto the letter tiles (BCD and FGHIJ).
- Their final positions must ascend from left to right (`A < B < C < D`).

### Manual Strategy

1. **Move A to the left and park D on I.** Push D up into the upper hallway, bring A out of the far-right alcove and slide it across the bottom corridor to the left, move C into the center column, and push D up onto I.

   ```text
   wdwsaaasaawwdwwddsddwddsdsdsaaaaaaddwwddaaaaswwaassdaassddwddsdwdddww
   ```

2. **Park A on D.** Drop B into the bottom corridor, push C into the upper-right hallway, and push A straight up onto D.

   ```text
   aaaaa swwaassdsdddwsaaww
   ```

   Enter the sequence without the space: `aaaaaswwaassdsdddwsaaww`.

3. **Slide D to J and park B on F.** Push D one tile right onto J, then bring B across the bottom and up through the middle gap onto F.

   ```text
   ddwdddsssaaawwaassdsdwww
   ```

4. **Park C on I.** Loop under C and push it up onto I.

   ```text
   ddaassdddww
   ```

### Programmatic Verification (BFS)

A canonical-state breadth-first search over the board explores all 196,320 reachable states and confirms there is only one valid winning configuration (127 moves optimal):

```text
############
##BCA#BGHCD#
#  #     @##
#    # ##  #
# #        #
#   #  #####
############
```

Crate A covers D, producing `BCA` across `BCD`. Crates B, C, and D cover F, I, and J, producing `BGHCD` across `FGHIJ`. Reading the top row across the wall divider gives the final code: **`BCA-BGHCD`**.
