Lfb.h, lfb.c
------------

`lfb_init()` sets up resolution, depth, and color channel order. Also queries framebuffer's address.

`lfb_print(x,y,s)` displays a string on screen with fixed-sized glyphs using PSF.

`lfb_proprint(x,y,s)` displays a string on screen with proportional SSFN font.

Font.psf
--------

The font file. Use any file from /usr/share/kbd/consolefonts. Unicode table is not supported. Translating
characters to glyph index using that table (instead of one-to-one relation) is a homework for you. This font
is generated from the original IBM PC VGA 8x16 Font ROM, and includes 127 glyphs.

Font.sfn
--------

One of the biggest drawbacks of PSF that it does not store glyph metrics. To support UTF-8 strings, you will
need proportional fonts (that is, 8x16 bitmaps for Latin script and 16x16 for CJK glyphs for example). So I've
added a demonstration on how to use [Scalable Screen Font](https://gitlab.com/bztsrc/scalable-font2) to
overcome this. More information, example fonts and font converter can be found in the SSFN repository.
