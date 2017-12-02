This ZIB file contains most of the card images, I say most because the other [cardcropHD401](https://github.com/Arefu/Wolf/wiki/cardcropHD401-JPG-ZIB) file contains all the DLC cards, below is an example:

![3900](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/ZIB%20Assets/3900.jpg)

These files differ from [Busts ZIB](https://github.com/Arefu/Wolf/wiki/Busts-ZIB) they are JPG files, there technical spec is 304 High, 304 Wide, and a colour depth of 24. I have tried with other sizes the game will shrink the image, however try keep within the margin so it won't break anything unforeseen.

The file structure is one of the easier ones to make repack tools for as the file names are usually 4 numbers followed by .JPG as its extension, sometimes there are 3 numbers, but that is nothing compared with whole character names and emotions as in [Busts ZIB](https://github.com/Arefu/Wolf/wiki/Busts-ZIB).

The fields should add up to 40 for this file.

`Buffer –4 Bytes E.G: Fill With 00.`

`Offset - 4 Bytes E.G: 00069F10`

`Buffer -  4 Bytes Fill With 00.`

`File Name – Can Be Variable E.G: 31303030302E6A7067`

`Buffer - Until Next File E.G: Fill With 00.`

`Total - 64.`

***

_Notes:_

The "File Name" fields can be a varied, so make sure to add a check that the file name length is a standard 9 for most files in this arcihve. Be sure to add to the buffer how many characters this is less than 9.