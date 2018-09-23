
# Identifier
| Identifier | Value | Value (Endianess Flip) | Description |
| ------------- | ------------- | ------------- | ------------- |
| MDCX | 0x4D444358 | 0x5843444D | Model Information |
| MDC7 | 0x4D444337 | 0x3743444D | Model Information |
| MDL7 | 0x4D444C37 | 0x374C444D | Model Information (without sub_004CD570) |
| MDO7 | 0x4D444F37 | 0x374F444D | Model Information (without sub_004CD570) |
| MDP7 | 0x4D445037 | 0x3750444D | Model Information (without sub_004CD570) |
| MDLX | 0x4D444C58 | 0x584C444D | Model Information (without sub_004CD570) |
| MDOX | 0x4D444F58 | 0x584F444D | Model Information (without sub_004CD570) |
| MDPX | 0x4D445058 | 0x5850444D | Model Information (without sub_004CD570) |
| TXT7 | 0x54585437 | 0x37545854 | Texture |
| MDH7 | 0x4D444837 | 0x3748444D | - |
| MDHX | 0x4D444858 | 0x5848444D | - |
| FACE | 0x46414345 | 0x45434146 | - |
| CLSG | 0x434C5347 | 0x47534C43 | - |
| FACX | 0x46414358 | 0x58434146 | - |
| CLSX | 0x434C5358 | 0x58534C43 | - |
| LIGT | 0x4C494754 | 0x5447494C | - |
| MAI  | 0x4D414920 | 0x2049414D | - |
| WBTR | 0x57425452 | 0x52544257 | - |
| SVMD | 0x53564D44 | 0x444D5653 | - |
| SHDS | 0x53484453 | 0x53444853 | - |
| USE  | 0x55534520 | 0x20455355 | - |
| fREe | 0x66524565 | 0x65455266 | - |

## MDCX
### Header
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x4D444358 (MDCX) | MDCX Identifier |
| 0x04 | 0x04 | - | TEX7 Offset |
| 0x08 | 0x04 | - | Offset to something |
| 0x0C | 0x04 | - | Count of entries |

#### Offset to something (0x08)
This offset is used by the sub_004C84E0 routine and this routine jumps all over the place, even over other MDCX identifier.

#### Unknown entries
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | Unknown |
| 0x04 | 0x04 | Unknown |
| 0x08 | 0x04 | Unknown |
| 0x0C | 0x04 | Entry Index |

Each entry is 16 byte long.
If entries are present than after the entries there is an 8 byte thingy for each entry.
They look something like vertex indices to use same vertices/faces multiple times ([VBO Indexing](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-9-vbo-indexing/)) because some XB01's locations are missing.

#### XB01 Location Dictionary
After the unknown entries (if present, else they come right after the header) there is an dictionary with all the XB01 locations which hold the faces infos. The sub_004CD570 routine modifies these location entries, which is called BEFORE the sub_004C84E0 routine.

## TXT7
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x54585437 (TXT7) | TXT7 Identifier |