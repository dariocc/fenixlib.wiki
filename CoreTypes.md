The ```FenixLib.Core``` exposes the core types upon which the library is built.

* ```Sprite```
* ```SpriteAsset```
* ```Glyph```
* ```BitmapFont```

(There are some other core types, but we will have a look at them at the end).

These types model the ground concepts that the library allows to work with. Since FenixLib is a library intended for use with PixTudio, Bennu GD, DivDX and other DIV-derivate languages, it is logical that the definition of these types shares many of the ideas behind the concepts of Fpg, Map and Fonts of those languages. As it will be seen though, FenixLib uses different terminology and the concepts are slightly broader and are not strictly tight to the restrictions of the Fpg, Map and Font formats.

## Sprites
Sprites in FenixLib associate graphic data (i.e. a 2d image) with a description and a collection of coordinates called [Pivot Points](PivotPoints). This added information is relevant (useful) in the context of game programming.

## Sprite Assets
Since games can require tons of sprites, it makes sense to arrange them in _collections of sprites_ which make them easier to deal with and sometimes provide benefits in terms of performance because several sprites are loaded at once. This is exactly what the Sprite Asset concept represents. A Sprite Asset in FenixLib, imposes some additinoal restrictions to the type of sprites it can contain. Besides, an Sprite Asset assigns a unique numeric id that can be used to retrieve a certain Sprite within the collection.

## Bitmap Fonts

## Glyphs
Glyphs are in essence 2d images with some additional properties that make them useful to be used as each of the characters that compose a BitmapFont. The properties store information that is used when the glyphs are arranged together to compose a text.
