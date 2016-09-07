The ```FenixLib.Core``` exposes the core types upon which the library is built.

* ```ISprite```
* ```ISpriteAssortment```
* ```IGlyph```
* ```IBitmapFont```
* ```IPalette```

These types model the ground concepts that the library allows to work with. Since FenixLib is a library intended for use with PixTudio, Bennu GD, DivDX and other DIV-derivate languages, it is logical that the definition of these types shares many of the ideas behind the concepts of Fpg, Map and Fnt of those languages. As it will be seen though, FenixLib uses different terminology, the concepts are slightly broader and are not tight to the restrictions of the Fpg, Map and Font formats.

## Concepts

### Graphic
A graphic is FenixLib concept's for a 2D raster image defined by their width, height and pixels. The ```IGraphic``` interface models this concept. Access to the pixel information is possible via the ```PixelData``` property, which is of type  ```byte[]```.

There many possibilities on how to store pixel information or, in other words, ways that determine how the ```PixelData``` needs to be read during in order to "draw" the image. The different ways to store pixel information leads to what usually is called _pixel formats_. In FenixLib the pixel format concept is defined by the the static enummeration class ```GraphicFormat```.

The different graphic formats in FenixLib are motivated by the different graphic formats that can be internally used in PixTudio, BennuGD and DIV, and the interpretation of the pixel data information is done in consonance with those languages.

* Monochrome graphics.
  Monochrome graphics can only contain black or white pixels. Each byte in the ```PixelData``` array contains up
  to 8 pixels, determined by the value of the each bit in the byte (a 0 is a _black_ and 1 _white_). The fact
  that several pixels are stored in the same byte makes the Monochrome graphic format a _packed format_.
  The pixels are stored by _rows_ of n-tuples of bytes. The last byte of each row may contain up to 7 bits that are not 
  used if the width of the graphic is not multiple of 8.

* Indexed graphics.
  In indexed graphics every pixel is stored in one byte. However, the byte value does not directly represent a color
  but an _index_ in a _color table_ called _palette_. A palette can contain up to RGB 256 colors.

* 16bpp graphics.
  In this type of graphic every pixel is stored in two bytes. The first 5 bits are used for the red component, followed by 6 bits for the green component and the last 5 bits for the blue component. Transparency in these graphics is represented by color 0x0000, this is however a BennuGD / PixTudio specific convention.

* 32bpp graphics.
  Every pixel is stored in four bytes, with one byte for each alpha, red, green and blue components. Because a whole byte is reserved for the _alpha channel_, 32bpp graphics support several transparency levels.

### Sprites
Sprites in FenixLib associate a graphic with a description and an ordered collection of coordinates called [Pivot Points](PivotPoints). This added information is relevant (useful) in the context of game programming because they allow to 
define _virtual points_. The pivot point number 0 is called the _center of the sprite_ as it is used during drawing
operations to center the sprite on the screen. ```ISprite``` interface represent this concept inside FenixLib.

### Sprite Assortments
Since games can require tons of sprites, it makes sense to arrange them in _collections of sprites_. This makes it both easier to work with them but also can provide performance benefits. Collections of sprites are represented in FenixLib by the ```ISpriteAssortment``` type. Sprite assortments implementations are not mere containers, but impose some restrictions to the type of sprites it can contain. Sprite assortment assigns also a unique numeric identifier to each Sprite so as it can be later retrieved.

### Bitmap Fonts
Computers rely on the use of fonts to display text in your computers. Each font contains information necessary to draw the shape of individual characters. Most of the fonts used today in text-processing applications are _vectorial_, meaning that each character can be scaled and rendered at any size without loosing quality because the _shape_ of each character is described in a _vectorial_ way.

Unfortunately, the process of scaling and rendering fonts is a processor intensive task. This extra processing is unacceptable in games where the hardware is already under immense pressure.

A Bitmap Font stores the information of the individual characters as bitmap images (pixels) instead of vectorial images. This has the drawback of making the font fixed in size, but the advantage of being much faster to be rendered.

In FenixLib, Bitmap Fonts are composed by individual character representations called Glyphs. These fonts have besides an associated Font Encoding, which determines which glyph is used to represent which character. Bitmap fonts in FenixLib are represented by the ```IBitmapFont``` interface.

### Glyphs
Glyphs are in essence graphics with some additional properties that make them useful to be used as each of the characters that compose a BitmapFont. The properties store information that is used when the glyphs are arranged together to compose a text. The interface that models this concept in FenixLib is ```IGlyph```.