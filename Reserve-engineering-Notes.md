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

### Checksum
The Header checksum is calculated with the MurmurHash2 hash function
using the following parameters:
| Parameter | Value |
| ------------- | ------------- |
| Initialization Seed | 66EE5D0h |
| Initialization Seed | 66EE5D0h |
* initialization seed = 66EE5D0h
* m = 5BD1E995h
* r = 18h


* Identifier (4 Bytes)
* Unknown2 (4 Bytes)
* Unknown3 (4 Bytes)
* Reserved1 (4 Bytes)
* Timestamp (4 Bytes)
* Reserved2 (4 Bytes)
* RenderType (4 Bytes)
* Reserved3 (4 Bytes)
* Unknown4 (4 Bytes, Hash of the header?)
* Reserved4 (4 Bytes)
* TacSize (4 Bytes)
* Reserved5 (4 Bytes)
* Unknown5 (4 Bytes)
* Reserved6 (4 Bytes)
* Unknown6 (4 Bytes)
* Unknown7 (12 Bytes, Or 3 x 4 Bytes?)

File Entry

* 4 Byte  - padding (at file begin)
* 4 Byte  - file_begin pointer
* 4 Byte  - padding
* 4 Byte  - file_size value
* 4 Byte  - padding
* 12 Byte - file_unknownhash (Or 3 x 4 Bytes?)