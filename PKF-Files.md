The PKF file is an container for storing various files.

# Header (16 Bytes)
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x50414B46 (PAKF) | PKF Identifier |
| 0x04 | 0x04 | - | Content Size |
| 0x08 | 0x04 | - | Unknown |
| 0x0C | 0x04 | - | File Count |

# File Entry
The first entry is an DUMY entry which is not included in the file count.
