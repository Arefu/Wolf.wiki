## YGO_DATA.toc Information


This file has a "header" of `UT` I still personally don't know what this is, but my guess it's something to-do with the [PhyreEngine](https://en.wikipedia.org/wiki/PhyreEngine). The lines in this file are arranged like this: 

`117dbdd0 15 cardcropHD400.jpg.zib`

The first column is the file size in HEX, so first you'd want to translate it to DEC, which yields: `293453264` Now this is in Bytes, which returns `293.453264` in Megabytes. The second column had me stumped for a very long time, it's just the HEX length of the file name. `cardcropHD400.jpg.zib`'s length in DEC is `21`, which in HEX is `15`. So following this logic I wrote [Onomatopaira](https://github.com/Arefu/Wolf/tree/master/Onomatopaira). However, if you follow this exactly you'll soon notice all the files aren't really fulled with content that makes sense. It's because this game's content inside of YGO_DATA.dat is aligned to the 4th Byte, this means I had to implement a check that makes sure the file size is evenly divisible by 4. So, using `cardcropHD400.jpg.zib` as an example.

```csharp
while(FileSize % 4 != 0)
	FileSize++;
```

Which artificially inflates the file size, and in doing so it also makes the files legible content wise so then I could start work on making other tools. This is all the information I feel like I need