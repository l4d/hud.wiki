**Installing the HUD**
------------------
1. Disable and remove any existing mods to prevent possible conflicts.

3. Download the zip from the code tab.

4. Extract the contents that are inside of the `hud-master` folder to your Left 4 Dead directory:  
   
 **x64** C:\Program Files (x86)\Steam\steamapps\common\left 4 dead\left 4 dead

 **x32** C:\Program Files\Steam\steamapps\common\left 4 dead\left 4 dead
5. You will be promoted to overwrite some files, select 'yes to all'.
6. You must now install a custom font that should be in:

 **x64** C:\Program Files (x86)\Steam\steamapps\common\left 4 dead\left 4 dead\font
 
 **x32** C:\Program Files\Steam\steamapps\common\left 4 dead\left 4 dead\font

5. You should see a `jeffrey.ttf` font file. Double click it and then click install. If you're on an older version of Windows prior to Windows 8, you will need to install it manually by copying the font file to the `C:/windows/fonts` directory.

**Uninstalling the HUD**
------------------
1. From the Library section, right-click on Left 4 Dead and select Properties from the menu.

2. Select the Local files tab and click the Verify integrity of game cache... button.

3. Steam will verify the game's files and replace the modified files with the default files - this process may take several minutes.

**Modifying the HUD**
------------------
You will need a text editor to modify the HUD.  [Notepad++](https://notepad-plus-plus.org/) is better than Windows notepad. All modifications will pertain to editing .res files. To open these files, right click the file I list, and click "open with" and then select Notepad++ or Windows Notepad if you don't want to install Notepad++.

To view changes in game, use the console command `hud_reloadcsheme` to refresh the hud after you save your changes in the text editor. This will make it a lot faster to see your changes without having to relaunch the game every time you make an edit.

**Modifying the Crosshair**
-----------------------
@ \left 4 dead\left4dead\scripts\hudlayout.res

To **modify the color**, use find (ctrl+f) and type in `tut1` and click find. You should be brought to the following line of code:
> "fgcolor_override" 		"255 255 255 255" //tut1

 This is an [RGBA](https://en.wikipedia.org/wiki/RGBA_color_space) value and will modify the color of the the crosshair. So if you want something like red, you would do: 
 > "fgcolor_override" 		"255 0 0 255" //tut1

To **modify the size**, use find (ctrl+f) and tpye in `tut2` and click find. You should be brought to the following line of code:
> "font"					"xhair16" //tut2

You have the option of 20 different sizes and can change it by modifying the `xhair16` value from `xhair1` through `xhair20`. So if you want to make the crosshair bigger from default, you would do:
> "font"					"xhair18" //tut2

To **modify the style**, use find (ctrl+f) and tpye in tut3 and click find. You should be brought to the following line of code:
> "labeltext"				"4" //tut3

Now pick your style from this [image](https://drive.google.com/file/d/0B15LgQ1PwzQpWEIzeGVCcUlPMUU/view?usp=sharing) and change the value to the one from the image. For instance if you want to pick the + that is listed as 2 on the image, you would change the value to the following:
> "labeltext"				"2" //tut3

You can also choose to leave the default crosshair on, or turn it off using `cl_crosshair_alpha 0`.

----------


More modification edits to come at a later point.