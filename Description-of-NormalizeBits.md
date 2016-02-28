**Just what in the hell is "NormalizeBits"?**

When converting bitmaps for the c64, each 8x8 cell can have 4 colors - cell color, multicolor 1, multicolor 2, and background.  If all of the cells in an image don't use the same scheme for arranging these colors (encoded as bitpairs on the c64), demo effects become more complicated, if not impossible.

This tool forces an image to use the same bitpair for a given color or colors throughout.


