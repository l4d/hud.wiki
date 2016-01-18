**Modifying the HUD**
------------------
You will need a text editor to modify the HUD.  [Notepad++](https://notepad-plus-plus.org/) is better alternative to Windows notepad. All modifications will pertain to editing .res files. To open these files, right click the file I list, and click "open with" and then select Notepad++ or Windows Notepad if you don't want to install Notepad++.

To view changes in game, use the console command `hud_reloadcsheme` to refresh the hud after you save your changes in the text editor. This will make it a lot faster to see your changes without having to relaunch the game every time you make an edit.

**Modifying the Crosshair**
-----------------------
**File location is \left 4 dead\left4dead\scripts\ [hudlayout.res](https://github.com/l4d/hud/blob/master/scripts/hudlayout.res)**


To **modify the color**, use find (ctrl+f) and type in `tut1` and click find. You should be brought to the following line of code:
> "fgcolor_override" 		"255 255 255 255" //tut1

 This is an [RGBA](https://en.wikipedia.org/wiki/RGBA_color_space) value and will modify the color and transparency of the the crosshair. So if you want something like a solid red, you would do: 
 > "fgcolor_override" 		"255 0 0 255" //tut1

To **modify the size**, use find (ctrl+f) and type in `tut2` and click find. You should be brought to the following line of code:
> "font"					"xhair10" //tut2

You have the option of 20 different sizes and can change it by modifying the `xhair10` value to `xhair1` through `xhair20`. So if you want to make the crosshair bigger from default, you would do:
> "font"					"xhair18" //tut2

To **modify the style**, use find (ctrl+f) and type in tut3 and click find. You should be brought to the following line of code:
> "labeltext"				"1" //tut3

Now pick your style from this [image](https://drive.google.com/file/d/0B15LgQ1PwzQpWEIzeGVCcUlPMUU/view?usp=sharing) and change the value to the one from the image. For instance if you want to pick the + that is listed as 2 on the image, you would change the value to the following:g
> "labeltext"				"2" //tut3

You can also choose to leave the default L4D crosshair on, or turn it off using `cl_crosshair_alpha 0`.

----------


More modification edits to come at a later point.