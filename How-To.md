**A big special thanks to [Jeronimous](https://steamcommunity.com/id/jeronimous/) for these wonderful tutorials. Without him they probably would've never been written.**

**Also, a special thanks to [Ceisuz](https://github.com/Ceisuz
) for making his [Blue Eyes White Dragon](#blue-eyes-white-dragon) tool and related tutorial**


# **Tutorial:** Descriptions And How To Use The Tools



>First of all, make sure your Windows is showing file extensions. Some of the files you'll need to manage in order to use these tools are extension sensitive and sometimes even have the same name, save for their extension.
>If you're not sure, you can search the Internet for "how to make Windows show file extensions".

>Goes without saying but *don't* mess with any files or tools while the game is open. Close the game before doing anything.







## **Table of Contents**

- [Downloading the tools from Github](#downloading-the-tools-from-github)
- [Onomatopaira](#onomatopaira)
- [Relinquished](#relinquished)
- [Lithe](#lithe)
- [Abaki](#abaki)
- [Cyclone](#cyclone)
- [Vortex](#vortex)
- [Elroy](#elroy)
- [Launch_Ldr](#launch_ldr)
- [Embargo](#embargo)
- [Previewer](#previewer)
- [Wolf](#wolf)
- [Blue Eyes White Dragon](#blue-eyes-white-dragon)







## Downloading the tools from Github



- Go to: https://github.com/Arefu/Wolf/

- Click the green button on the right side, called **_Clone or download_**.
![1.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/1.png)

- Then click on the **_Download ZIP_** option. You'll start downloading the **_Wolf-master.zip_** file.
![2.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/2.png)







### Extracting the tools



- Extract the downloaded file using a program like *7-zip* or *Winrar*.
![3.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/3.png)

- A folder called `Wolf-master` will be extracted from the **_Wolf-master.zip_** file.
![4.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/4.png)







### Accessing the tools



Open the extracted `Wolf-master` folder. Then inside it, open the `bin` folder, and inside that, open the `Debug` folder (`Wolf-master\bin\Debug\`).
![5.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/5.png)

Inside this folder are the executable files for using the modding tools.



#### The tools are:

- [Onomatopaira.exe](https://github.com/Arefu/Wolf/tree/master/Onomatopaira)
- [Relinquished.exe](https://github.com/Arefu/Wolf/tree/master/Relinquished)
- [Lithe.exe](https://github.com/Arefu/Wolf/tree/master/Lithe)
- [Abaki.exe](https://github.com/Arefu/Wolf/tree/master/Abaki)
- [Cyclone.exe](https://github.com/Arefu/Wolf/tree/master/Cyclone)
- [Vortex.exe](https://github.com/Arefu/Wolf/tree/master/Vortex)
- [Elroy.exe](https://github.com/Arefu/Wolf/tree/master/Elroy)
- [Launch_Ldr.exe](https://github.com/Arefu/Wolf/tree/master/Launch_Ldr)
- [Embargo.exe](https://github.com/Arefu/Wolf/tree/master/Embargo)
- [Previewer.exe](https://github.com/Arefu/Wolf/tree/master/Previewer)
- [Wolf.exe](https://github.com/Arefu/Wolf/tree/master/Wolf)
- [Blue Eyes White Dragon.exe](https://github.com/Arefu/Wolf/blob/master/bin/Debug/Blue%20Eyes%20White%20Dragon.exe)

![6.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/6.png)

Please read on in order to see how you're going to use all the programs. If you have any questions or the programs crash for you please report it to Johnathon/Arefu either using a Github issue on this site with as much information as you can, or join the project's Discord found [here](https://discord.gg/a4Ync3M).








# *[Onomatopaira](https://github.com/Arefu/Wolf/tree/master/Onomatopaira)*


Used to extract the game's files.



## How to use:

1. Run *Onomatopaira.exe*
![7.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/7.png)

2. The program will ask you to select a file.

3. Navigate to your game's root directory (`Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist\`) and select the **_YGO_DATA.toc_** file *(the smaller of the two YGO_DATA files in this folder, usually it's about *78KB*)*. Click **Open** at the bottom right of the window *(make sure the game isn't running, or that file may be flagged as read-only)*.
![8.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/8.png)

4. Wait for the program to finish running.
![9.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/9.png)

5. Now your extracted game files are in a newly created folder, called `YGO_DATA`, in the same place as the **_Onomatopaira.exe_**
![10.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/10.png)







# *[Relinquished](https://github.com/Arefu/Wolf/tree/master/Relinquished)*


Used to unpack *.zib* files.



## How to use:

1. Run **_Relinquished.exe_**
![11.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/11.png)


2. The *.zib* files you can unpack are inside the YGO_DATA folder you get after using **_[Onomatopaira.exe](https://github.com/Arefu/Wolf/wiki/Onomatopaira)_**

3. There are five *(four without the DLC)* different *.zip* files you can unpack. Select the one you want and click **Open** on the bottom right side of the window.
![12.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/12.png)





#### **busts.zib**


These are the characters' busts pictures used as avatars for the decks, for both the player and AI. In the campaign they are predetermined by what characters you're playing as and against, but they're still from this file.

After you've opened the *.zib* file with **Relinquished**, it will create a folder in the same place as **_Relinquished.exe_**, called `busts.zib Unpacked`.
![13.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/13.png)

You can edit those images whoever you want, except to change their names. Also I haven't tested changing their original dimensions, so I don't know what the side-effects of that are. Try to always keep them in the same image pixel dimensions as the original to avoid unpredictable results.





#### **cardcropHD400.jpg.zib** *&* **cardcropHD401.jpg.zib**


The file **cardcropHD400.jpg.zib** stores all the images for the card arts used in the main game. **cardcropHD401.jpg.zib** is for the DLC cards.

After you've opened the *.zib* file with **Relinquished**, the program will start to unpack all of the images. The **cardcropHD400.jpg.zib** file may take a while; wait for it to finish.
![14.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/14.png)

A folder called `cardcropHD400.jpg.zib Unpacked` will be created in the same place as **_Relinquished.exe_**
![15.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/15.png)

You can edit those images whoever you want, except to change their names. Also I haven't tested changing their original dimensions, so I don't know what the side-effects of that are. Try to always keep them in the same image pixel dimensions as the original to avoid unpredictable results.





#### **decks.zib**


These are the files that store all deck information for all characters in the (probably) whole game.

After you've opened the *.zib* file with **Relinquished**, the program will create a folder in the same place as **_Relinquished.exe_**, called `decks.zib Unpacked`.
![16.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/16.png)

Currently you can't edit those files with the *Wolf-tools*, but you can *(probably)* move them around and replace them with one another. More information soon.





#### **packs.zib**


These are the files that store all card information relating to the battle/booster pack options.

After you've opened the *.zib* file with **Relinquished**, the program will create a folder in the same place as **_Relinquished.exe_**, called `packs.zib Unpacked`.
![17.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/17.png)

Currently you can't edit those files with the Wolf-tools. Little info is known. Messing with those files is not advised. More information soon.







# *[Lithe]( https://github.com/Arefu/Wolf/tree/master/Lithe)*


Used to convert the **credits.dat** file, which is used to store the game's credits, into a *.txt* file that can be edited with any text editor. It also converts that *.txt* file back to *.dat* format, to be read by the game.



## How to use:

1. Run **_Lithe.exe_**

2. Select and open the game's *.dat* credit file, located at `\Wolf-master\bin\Debug\YGO_DATA\main\ui\credits\` after extracting the game's files with **[Onomatopaira.exe](https://github.com/Arefu/Wolf/wiki/Onomatopaira)**
![18.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/18.png)

3. The program will create a *.txt* file named **credits.txt** in the same place as **_Lithe.exe_**
![19.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/19.png)

4. You can edit that *.txt* file whoever you want, EXCEPT what's between the two * at the end (like *wwise_white*). Those are references to file names, messing with them without knowing what you're doing will make the game crash on startup.

5. After you're done editing the **credits.txt** file, open **_Lithe.exe_** again, but this time instead of selecting **credits****_.dat_**, you'll select the **credits****_.txt_** file you just edited.

6. The program will create a new **credits.dat** file, in the same place as **_Lithe.exe_**, that you can then replace (manually) the original file with (at `\Wolf-master\bin\Debug\YGO_DATA\main\ui\credits\`).
![20.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/20.png)







# *[Abaki](https://github.com/Arefu/Wolf/tree/master/Abaki)*

Used to to load, modify and export the game's *.BND* string files. It has it's own GUI *(Graphical User Interface)*.



## How to use:

1. Run **_Abaki.exe_**

2. Click **File**, at the top left of the window, and then **Load**.
![21.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/21.png)

3. The program will ask you to select a file.

4. You can select any of the *.BND* files located at `\Wolf-master\bin\Debug\YGO_DATA\strings\` after you have extracted the game's files with [Onomatopaira.exe](https://github.com/Arefu/Wolf/wiki/Onomatopaira)
![22.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/22.png)

5. After you've selected a file, all the strings stored in that file will appear under **Current Strings** inside the program. You can select any of those and modify them whoever you want, under **Change Strings**. To apply your modifications click the big **Save Change** button. Many special characters haven't been tested, so be careful adding those.
![23.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/23.png)

6. After you've done all the modifying you want click **File** again, at the top left of the program, and select **Export**.

7. The program will create a new file, in the same folder as **_Abaki.exe_**, with your modified string file that has the same name as the original *.BND* file you loaded into the program.
![24.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/24.png)

8. Now you can manually replace the original file (at `\Wolf-master\bin\Debug\YGO_DATA\strings\`) with your modified one.







# *[Cyclone](https://github.com/Arefu/Wolf/tree/master/Cyclone)*

Used to repack .zib files from their unpacked folders.



## How to use:

1. Run **_Cyclone.exe_**

2. Navigate to and select the unpacked `.zib Unpacked` FOLDER that was extracted with [Relinquished.exe](https://github.com/Arefu/Wolf/wiki/Relinquished)
![25.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/25.png)

3. When you click **OK** the program you run. It may take a while to finish or it'll be so fast you won't even notice, it depends on the size of the selected folder. Afterwards it will create a new *.zib* file, in the same folder as **_Cyclone.exe_**, with the original name of the file you extracted the folder from (as long as you didn't mess with that folder's name, which you shouldn't have).
![26.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/26.png)

4. Now you can manually replace the original file (at `\Wolf-master\bin\Debug\YGO_DATA\`) with your modified version.








# *[Vortex](https://github.com/Arefu/Wolf/tree/master/Vortex)*

Used to repack the extracted `YGO_DATA` folder into both *YGO_DATA***_.dat_** and *YGO_DATA***_.toc_** files to be read by the game.



## How to use:

1. Run **_Vortex.exe_**

2. Navigate to and select the `YGO_DATA` folder inside `\Wolf-master\bin\Debug\` that was created with [Onomatopaira.exe](https://github.com/Arefu/Wolf/wiki/Onomatopaira)
![27.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/27.png)

2.5 If your game is not setup on Steam properly the program will now ask you for your game's *.exe*. Just select **YuGiOh.exe** inside the your game's install directory. If the program doesn't ask you for this, it's normal, it just means it was able detect the game in your Steam's games folder as expected.

3. Wait for the program to finish running (may take a while depending on how much modification you made to the original files and their sizes).

4. The program will then create two new files inside `\Wolf-master\bin\Debug\` , **YGO_DATA.dat** and **YGO_DATA.toc**.
![28.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/28.png)

5. To run the game with these modified files you need to copy/move BOTH of them into your game's root folder, the same place with **YuGiOh.exe** (usually `Steam\steamapps\common\Yu-Gi-Oh! Legacy of the Duelist\`), and overwrite the two files with the same name already there `(make a backup of them first!)`.







# *[Elroy](https://github.com/Arefu/Wolf/tree/master/Elroy)*

Used to load, edit and save the game's save file *(savegame.dat)*. It has it's own GUI *(Graphical User Interface)*.
It can import, export and overwrite your Decks, modify your Campaign progress and edit some other stats that are stored in your game's save file.
**Make sure to** **_BACKUP_** **your save file before you even LOAD it into the program, because if you exit the program without saving a loaded file it WILL BREAK THAT SAVE FILE and you'll lose your data.**



## How to use:

1. Run **_Elroy.exe_**

2. When you first open the program it won't let you do anything until you load up a save file first. Click **File** at the top left and then **Open**.
![29.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/29.png)

3. Navigate to your save file's location (usually `\Steam\userdata\<Your Steam ID>\480650\remote\`) and select the **savegame.dat** file.
![30.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/30.png)

4. Now you can modify whatever data the program will let you, including your decks and campaign progress. The GUI should be fairly simple and self-explanatory *(As the program's features are expanded and the need for more explanation rises, this tutorial will be updated as such)*.

5. Click **File** and then **Save** to save your edited save file. The program will save the modifications directly to your original save file, so you don't have to do anything else to apply them.
![31.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/31.png)

**_WARNING!_** **You have to save before exiting the program every time you load a save,** **_even if you don't make any modifications,_** **or you will break that save file! Please make a backup of your save file before even thinking of opening this program.**








# *[Launch_Ldr](https://github.com/Arefu/Wolf/tree/master/Launch_Ldr)*

Used to load plugins/*DLL* files to modify game behavior.

The Wolf-tools comes with a few plugins, currently. These are:
- **_FreeStore.dll_**
It makes you not lose any Duel Points when purchasing at the Card Shop.

- **_NoCrash.dll_**
A Plugin that aims to stop the game crashing.


## How to use:

1. Put any *.DLL* you want to inject into the game in the `Plugins` folder (`\Wolf-master\bin\Debug\Plugins\`)
![32.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/32.png)

2. Run **_Launch_Ldr.exe_** and wait for the game to launch.

3. The program's window will open and your game will be launched automatically.
![35.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/35.png)

4. You can check the program's window to see if the DLL files were injected successfully.
![36.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/36.png)


5. This is the *NoCrash.dll* plugin. Click **Ok** to continue with the game's launch.
![37.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/37.png)





# *[Embargo](https://github.com/Arefu/Wolf/wiki/Embargo)*

dll injector, this is mainly used for Johnathon/Arefu to test DLLs before letting Launch_LDR load them, or if someone wants to inject their own DLL once the game is running. This is likely to be either removed or replaced with a parameter in Launch_LDR at a later date so don't depend on this program.








# *[Previewer](https://github.com/Arefu/Wolf/tree/master/Previewer)*

Card editor and viewer.
(This program is currently WIP and you can't edit anything *yet*. Many features are missing, like the ability to open DLC cards)



## How to use:

1. Run **_Previewer.exe_**

2. Click **File**, in the top left, then **Open** and select **Cards**.
![33.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/33.png)

3. Select the card arts folder that was extracted with [Relinquished.exe](https://github.com/Arefu/Wolf/wiki/Relinquished) from a *.zib* file (it currently doesn't support DLC, so choose the `cardcropHD400` folder and not the `cardcropHD401` one).
![34.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/34.png)

4. Then it will ask you for a specific *File Indx* file. Navigate to your `\Wolf-master\bin\Debug\YGO_DATA\bin\` folder and select the **CARD_Indx_#.bin** file. # is where your language is set.

5. Now you can view all non-DLC cards in the game and their stats.







# *[Wolf](https://github.com/Arefu/Wolf/tree/master/Wolf)*

This will let you interact with all the other programs through a Graphical User Interface (GUI).
Work in Progress. This tutorial will not likely update as the program matures as it's interface is striving to be as simple as possible.




# *[Blue-Eyes-White-Dragon](https://github.com/Arefu/Wolf/tree/master/Blue%20Eyes%20White%20Dragon)*

A tool to easily customize all card artwork from the game.

## How to use:

1. Press the green "Clone or download" button on this
   [repository](https://github.com/shadowfox87/YGOTCGOCGPics323x323) 
   and unzip in to a local folder.


   ![38 - Clone or download.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/38%20-%20Clone%20or%20download.png)

2. Download the [cards.cdb](https://github.com/shadowfox87/ygopro2/blob/master/cdb/cards.cdb) from the ygopro2 project and save it to another local folder.

    ![39 - Download file.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/39%20-%20Download%20file.png) 

3. Extract the card images from the game with [Relinquished](#relinquished)

4. Run **_Blue Eyes White Dragon.exe_**

5. Select the location of your Yu-Gi-Oh! Legacy of the Duelist folder when prompted.

6. Browse for the 2 folders from step 1 and 2

    ![40 - Browse for the dowloaded files.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/40%20-%20Browse%20for%20the%20dowloaded%20files.png)

7. Press Auto Match All and let it sit for a while. It will now match every card from the game with 
   its counterpart from the ygopro2 image repository you just downloaded.

   ![41 - Auto match all.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/41%20-%20Auto%20match%20all.png)
      
   It does this based on the name of the card and looks it up in the card database you also downloaded.
      
   The Output window should tell you the current progress of the process.
      
   ![42 - Matching progress.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/42%20-%20Matching%20progress.png)
8. When it is done doing its thing you should end up with something looking like this:
   
   ![43 - Matching done.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/43%20-%20Matching%20done.png)

9. You can now scroll through all of the artwork effortlessly and see what the auto match have chosen as the image. If you do not agree with the specific match:

   ![44 - Wrong match example.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/44%20-%20Wrong%20match%20example.png)

   You can press the "Open Art Picker" button for the row

   ![45 - Artwork picker example.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/45%20-%20Artwork%20picker%20example.png)
   
   Then search for a card in the card database and press "OK" when you are satisfied.

   Alternatively you can browse for an image on your local PC with the "Browse for Image" button.

10. You can sort the columns after Height, Width, File Name, Card Name and Alternatives Found.
    The Alternatives column marks if other images are available for the specific card in the database.

    ![46 - Alternatives found.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/46%20-%20Alternatives%20found.png)

    The art picker will then include the found alternatives

    ![47 - Alternatives in art picker.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/47%20-%20Alternatives%20in%20art%20picker.png)

11. You can save your work to a file and load it again at another time by pressing the "Save Match" and "Load Match" buttons respectively

    ![48 - Save and load.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/48%20-%20Save%20and%20load.png)

12. When you are done just press the "Convert All" button and the tool will convert all the images to the correct jpg format to be used in the game. As of writing the tool supports png and jpg.
    
    ![49 - Convert all.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/49%20-%20Convert%20all.png)

    It will take a while so grab a cup of coffee while it converts.

    When it is done the folders will be placed in the \Resources\Output\ Directory.

    You need to copy the "Index.zib" file from the original folder you unpacked with [Relinquished](#relinquished) to the new folder before you can put your new images in to the game.

    \cardcropHD400.jpg.zib Unpacked\Index.zib -> \Resources\Output\cardcropHD400.jpg.zib Unpacked\
    \cardcropHD401.jpg.zib Unpacked\Index.zib -> \Resources\Output\cardcropHD401.jpg.zib Unpacked\

13. Use [Cyclone](#cyclone) to repack the 2 folders in to 2 zib files.
    
14. Copy the 2 zib files in to your extracted YGO_DATA folder
    
15. Use [Vortex](#vortex) to repack the YGO_DATA folder in to YGO_DATA.dat and YGO_DATA.toc
    
16. Copy those 2 files in your your game diretory and enjoy your new artwork.

NB: As the artwork for the pendulum card uses a different size than the rest of the artwork there is no central place to download these images. If you have your own collection for these you can place them in \Resources\Pendulums\ and the tool will give you the option to include them in the matching process. The names of the files must match their game file equivalent to work. 

   ![50 - Pendulum option.png](https://raw.githubusercontent.com/Arefu/Wolf/master/Wiki%20Assets/Tutorials/50%20-%20Pendulum%20option.png)