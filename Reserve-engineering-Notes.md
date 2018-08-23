Notes:

The DDS Format from Shenmue (at least 1) is a Nvidia texture tools based DXT1
https://github.com/castano/nvidia-texture-tools

But the game will also work with normal DXT1 DDS files
The game ignores hash checks? Passthrough of  all hash references and unknown values is pretty fine, the game seems to eat those without problems
my guess is that the hashes are just for reference for the executeable to know what file is needed or the validation warnings are just simply ignored by code

Header Specs

* Unknown1 (4 Bytes)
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