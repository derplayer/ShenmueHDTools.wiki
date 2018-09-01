Notes:

The DDS Format from Shenmue (at least 1) is a Nvidia texture tools based DXT1
https://github.com/castano/nvidia-texture-tools

But the game will also work with normal DXT1 DDS files
The game ignores hash checks? Passthrough of  all hash references and unknown values is pretty fine, the game seems to eat those without problems
my guess is that the hashes are just for reference for the executeable to know what file is needed or the validation warnings are just simply ignored by code

## TAD File

### Header
| Position | Length | Value | Description | Changeable |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x01000000 (1) | File Type Identifier | false |
| 0x04 | 0x04 | 0x05000000 (5) | Hardcoded Identifier | false |
| 0x08 | 0x04 | 0x02000000 (2) | Hardcoded Identifier | false |
| 0x10 | 0x04 | - | Timestamp (time_t) | true |
| 0x18 | 0x04 | 0x64783131 ("dx11") | Graphics API that should be used | false? |
| 0x20 | 0x04 | - | Header Checksum (MurmurHash2) | true |
| 0x28 | 0x08 | - | TAC File Size | true |
| 0x30 | 0x08 | - | Unknown | false |
| 0x38 | 0x04 | - | Unknown | false |
| 0x3C | 0x0C | - | Unknown | false |

### Checksum
The Header checksum is calculated with the MurmurHash2 hash function
using the following parameters:

| Parameter | Value |
| ------------- | ------------- |
| Initialization Seed | 66EE5D0h |
| m (multiplier) | 5BD1E995h |
| r (rotation) | 18h |

Only the first 56 Bytes of the header get hashed.

### File Entry Header

| Position | Length | Description | Changeable |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | Unknown | false |
| 0x04 | 0x08 | File start pointer inside TAC | true |
| 0x0C | 0x08 | File size | true |
| 0x14 | 0x0C | Unknown hash | true? |