# AFS
The AFS file is an container for storing various files.
This format only has indices and the file offsets/sizes which need to be mapped with the IDX file to use them in the game.

## Header (8 Bytes)
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x41465300 (AFS ) | AFS Identifier |
| 0x04 | 0x04 | - | Entry Count |

## File Entry (8 Bytes)
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | File Offset (divisible by 2048) |
| 0x04 | 0x04 | File Size |

The files inside the AFS are arranged in an 2048 byte block size.

# IDX (SM1)
The IDX file is an indices mapping file with filenames for the game.

## Header (8 Bytes)
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x49445830 (IDX0) | IDX Identifier |
| 0x04 | 0x02 | - | Entry Count + 1 (including Header) |
| 0x08 | 0x02 | - | Entry Count |

**NOTE: The header also has an padding so it is the size of an entry.**

## File Entry (20 Bytes)
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x0C | Filename |
| 0x0C | 0x02 | AFS Index |
| 0x0E | 0x02 | AFS Last Index |
| 0x10 | 0x04 | Unknown (Incrementing, some sort of offset) |

# IDX (SM2)

TODO

# IDX (HUMANS.IDX)

TODO