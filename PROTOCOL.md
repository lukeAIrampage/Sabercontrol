# SNV4 Pro: Bluetooth protocol (from a live capture of ForcePark on iPhone)

## Connection
- Device name: `FORCEPARK`
- Service `FFF0`
  - `FFF2`: **write commands here** (Write / Write Without Response)
  - `FFF1`: **saber replies here** (Notify; turn notifications on first)

## Frame
`55 AA` + length (`06`) + group + command + 4 value bytes + `AA`. 10 bytes in total.
Long replies (lists with names) use a bigger length byte and carry text in ASCII.

Every command gets an "OK" back: `55 AA 06 99 01 FF FF FF FF AA`.

## Tested on the real saber ✅
| Command | Bytes to send | Effect |
|---|---|---|
| Hello | `55AA06012000000000AA` | Sent by ForcePark right after connecting |
| Ignite | `55AA06010101000000AA` | Blade turns on. Saber reports `01 12` |
| Retract | `55AA06011100000000AA` | Blade turns off |
| Next color | `55AA06010C00000000AA` | Steps through the color palette: orange, pink, blue, violet, white, very pale blue, green, light blue, red |
| Blaster (probably) | `55AA06010300000000AA` | Short, narrow flashes at different points of the blade |
| Clash | `55AA06010400000000AA` | |
| Stab or swing? | `55AA06010500000000AA` | Bright pulse running from the hilt to the tip |
| Melt | `55AA06010600000000AA` | Flashing white band in the middle plus a strong grinding sound |
| Drag | `55AA06010700000000AA` | Drag sound; the tip did not flash |
| Force | `55AA06010800000000AA` | |
| Music (BGM) | `55AA06010A01000000AA` | Background music |
| Music, second command | `55AA06010A02000000AA` | Also music (maybe stop or next track) |
| Next preset/font | `55AA06010D01000000AA` | |
| Previous preset/font | `55AA06010D00000000AA` | |
| Blade style back | `55AA06010E01000000AA` | |
| Blade style forward | `55AA06010E00000000AA` | |
| Volume up | `55AA06010F04000000AA` | |
| Volume down | `55AA06010F05000000AA` | |

## Seen but not identified yet
- Lock-up hasn't been found yet. Candidates to test: `01 09`, `01 0B`
- `01 01 02`: turned the blade orange while it was on. Saber replies `01 13`
- `01 14`: asks for the blade state (the saber replies `01 12` = on or `01 13` = off); it doesn't change anything
- Group `02` = light effects:
  - `02 08`: asks for the effect count
  - `02 0A`: asks for the full list of names ("Run gradient", "Audioflicker", "Class fire", "Water ripples", "Half blade"…, about 30 of them)
  - `02 A1`: unknown
- Group `03` = sound fonts:
  - `03 18`: asks for the font count
  - `03 19`: asks for the list (names come back as "no description")
  - `03 01 xx`, `03 03 xx`, `03 05 xx`, `03 B4 xx`: unknown
- Unprompted state reports from the saber: `01 12` (blade on) and `01 13` (blade off / another state)
