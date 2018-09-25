The PKS file is an container for storing various files.
When looking more closely the PKS format looks just like an wrapper for the IPAC format.

# Header (16 Bytes)
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x50414B53 (PAKS) | PKS Identifier |
| 0x04 | 0x04 | - | IPAC Header Offset or Size |
| 0x08 | 0x04 | - | Unknown |
| 0x0C | 0x04 | - | Unknown |

# IPAC
All the offsets of the IPAC format are relative to the IPAC Header, so for every offset you need to add 16 Bytes or when creating an IPAC remove 16 Bytes, because the IPAC format does not know about the PKS Header.

## Header
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x50414B53 (IPAC) | IPAC Identifier |
| 0x04 | 0x04 | - | Offset to dictionary / Size of content  |
| 0x08 | 0x04 | - | File Count |
| 0x0C | 0x04 | - | Offset to dictionary / Size of content |

The file entry dictionary of the IPAC file format is at the end of the file.

## File Entry (20 Bytes)
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x08 | Filename |
| 0x08 | 0x04 | File Type/Extension |
| 0x0C | 0x04 | File Offset |
| 0x10 | 0x04 | File Size |

### File Types/Extensions
Types in the dictionary are limited.
For example the BIN and CHRM type needs to be reinterpret by reading the headers,
because they can contain PVR, SPR and many more file types (Look at Extended Types).

#### Dictionary Types
| Type | Extension | Description |
| ------------- | ------------- | ------------- |
| BIN | BIN | Generic Binary |
| CHRM | CRM | Character Model |
| CHRT | CHT | Character Properties |
| MAPM | MAP | Map Information |
| MOTN | MOT | Motion Data |
| AUTH | ATH | Sequence Data |
| DYNM | DYM | Dynamics Info |
| SCR0 | SRL | Scroll Data |

#### Extended Types
| Type | Extension | Description |
| ------------- | ------------- | ------------- |
| TEXN | SPR | Sprite Package |
| GBIX | PVR | PowerVR Texture (With Global Index) |
| PVRT | PVR | PowerVR Texture |
| SCNF | SNF | Subtitles Table |
| IWAD | IWD | LCD Table |
| WDAT | WDT | Weather Data |
| MVSD | MVS | MVS Data |
| MDP7 | MP7 | MP7 Model |
| MDC7 | MC7 | MC7 Model |
| MDPX | MPX | MPX Model |
| MDCX | MCX | MCX Model |
| HRCM | HCM | HCM Model |
| MDL7 | ML7 | ML7 Model |
| MDLX | MLX | MLX Model |
| GZIP | GZ | GZip Archive |
