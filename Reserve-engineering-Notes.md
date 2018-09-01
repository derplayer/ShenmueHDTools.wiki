Notes:

The DDS Format from Shenmue (at least 1) is a Nvidia texture tools based DXT1
https://github.com/castano/nvidia-texture-tools

But the game will also work with normal DXT1 DDS files
The game ignores hash checks? Passthrough of  all hash references and unknown values is pretty fine, the game seems to eat those without problems
my guess is that the hashes are just for reference for the executeable to know what file is needed or the validation warnings are just simply ignored by code
https://github.com/derplayer/ShenmueHDTools/wiki/_new
## TAD File

### Header (0x00 - 0x38) [56 Bytes]
| Position | Length | Value | Description | Changeable |
| ------------- | ------------- | ------------- | ------------- | 
| 0x00 | 0x04 | 0x01000000 (1) | File Type Identifier | false |
| 0x04 | 0x04 | 0x05000000 (5) | Hardcoded Identifier | false |
| 0x08 | 0x04 | 0x02000000 (2) | Hardcoded Identifier | false |
| 0x10 | 0x04 | - | Timestamp (time_t) | true |
| 0x18 | 0x04 | 0x64783131 ("dx11") | Graphics API that should be used | false? |
| 0x20 | 0x04 | - | Header Checksum (MurmurHash2) | true |
| 0x28 | 0x08 | - | TAC File Size | true |
| 0x30 | 0x08 | - | File Count | true |

After the TAD header there are 4 bytes for the file count again:

| Position | Length | Description | Changeable |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 0x38 | 0x04 | File Count | true |

### Checksum
The Header checksum is calculated with the MurmurHash2 hash function
using the following parameters:

| Parameter | Value |
| ------------- | ------------- |
| Initialization Seed | 66EE5D0h |
| m (multiplier) | 5BD1E995h |
| r (rotation) | 18h |

Before hashing the header zero the hash inside the header.

### File Entry Header [32 Bytes]
| Position | Length | Description | Changeable |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x08 | Unknown (Hash?) | ? |
| 0x08 | 0x08 | Unknown (Hash?) | ? |
| 0x10 | 0x08 | File start offset inside TAC | true |
| 0x18 | 0x08 | File size | true |

