# Busts ZIB
This ZIB file contains face shots of all the characters that are used during cutscenes of the game, as you can see using the image below as an example:

![yugimuto_neutral](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/ZIB%20Assets/yugimuto_neutral.png)

It is obviously a PNG, typically all the ones bundled by the game are 512px Wide, 512px High and a colour depth of 24. So if you're wanting to change the bust of a specific character I'd recommend to stay within these margins to avoid any complications.

This ZIB file structure is clean, as the file is only 29835392 Bytes long there isn't much padding between each file. However since the character names can be variable length this can cause it to be a tad annoying when wanting to repack the file, refer to my programs as to how I managed to do it.

To see how these files are laid out here is a  C/C++ style struct:
```cpp
struct Zib
{
int StartOffset; //Seek To This To Find The File
int FileSize; //How Many Bytes To Read
char[56] FileName; //What's The Name Of The File
}
```

```cpp
sizeof(Zib);
```
Should return 64 (0x40).

***

_Notes:_

The "FileName" fields can be a bit difficult to understand as it has a variable length, usually it is a good idea to open a ZIB file in HxD and see if you can spot a pattern in the file names. This means you should fill FileName with 00's to avoid any complications when repacking.

Some files may need to be manually readjusted on how many bytes to read in order to produce a valid file, "adriangecko_neutral.png" is an example of such a file.