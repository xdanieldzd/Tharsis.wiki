## TMX0 Image Files

### Header (offset 0x00)

|Offset|Data Type|Description|
|---|---|---|
|0x00|uint32|Unknown value|
|0x04|uint32|File size (bytes)|
|0x08|string|"TMX0" magic word|
|0x0C|uint32|Unknown value (zero?)|
|0x10|uint16|Unknown value|
|0x12|uint16|Image width (px)|
|0x14|uint16|Image height (px)|
|0x16|uint16|Color depth|
|0x18|uint32|Unknown value|
|0x1C|uint32|Unknown value|

Color depth is either 0x13 (8bpp) or 0x14 (4bpp). It is unknown if this field contains additional information besides the color depth, or if there is other possible color depths (ex. 2bpp, 16bpp).

### Palette data

The palette data follows directly after the TMX0 header, its total size depending on the header's color depth setting. Each color in the palette is stored (roughly) as RGBA8. There are two unusual things to note:

* The palette is stored with a sort of tiling or interleave pattern where, in every block of 32 colors, the two inner sets of 8 colors have to be swapped with one another. ([^1])

|Expected|0-7|8-15|16-23|24-31|
|:---|:---|:---|:---|:---|
|In TMX|0-7|16-23|8-15|24-31|

* Each palette entry's alpha value has to be scaled in a certain way; see the code in Tharsis' TMX0 class for details. ([^2])

[^1]: http://forum.xentax.com/viewtopic.php?p=30103#p30103
[^2]: http://forums.pcsx2.net/Thread-TMX-file-format-in-Persona-3-4

### Image data

The image data can be found right after the palette data. It is simply an array of indices into the palette where, depending on the color depth settings, each entry is either 4 or 8 bits long. Note that, when reading a 4-bit image bytewise, the nibbles have to be swapped to be ordered correctly.
