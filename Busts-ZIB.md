# Busts ZIB
This ZIB file contains face shots of all the characters that are used during cutscenes of the game, as you can see using the image below as an example:

![yugimuto_neutral](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/ZIB%20Assets/yugimuto_neutral.png)

It is obviously a PNG, typically all the ones bundled by the game are 512px Wide, 512px High and a color depth of 24. So if you're wanting to change the bust of a specific character I'd recommend to stay within these margins to avoid any complications.

This ZIB file structure is pretty clean, as the file is only 29835392 Bytes long there isn't much padding between each file, however, since the character names can be variable length this can cause it to be a tad annoying when you want to repack this file but below is typically what all data needs to add up to successfully repack this file. 

All feilfieldsd to add up to 40 for this file.

`Offset - First, 4 Bytes E.G: 00002391`

`File Size - Second, 4 Bytes E.G: 00027D1D`

`File Name - Third, VariVariablegth E.G: 61647269616E6765636B6F5F6E65757472616C2E706E67`

`Buffer - Until Next File E.G: Fill With 00.`

`Total - 40.`


***

_Notes:_

The "File Name" feilfelid be a bit diffdifficultunderstand as it has a varivariablegth, usually it is a good idea to open a ZIB file in HxD and see if you can spot a pattern in the file names.

The "Buffer" feilfield also be a bit annoying as since the "File Name" feilfield be varivariablewill break if you set a static way to write Buffer lenglengths

The "adriangecko_neutral.png" file won't write correctly because the offset in the ZIB is off by 1, so make sure to do a check on the file name before extracting and minus 1 from the current offset.