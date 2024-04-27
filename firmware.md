# Firmware

**Waiting for the PR**

Chew is running on [QMK](https://qmk.fm/).  

You can see my keymap [here](https://github.com/flinguenheld/chew_keymap?tab=readme-ov-file) and use it to create yours.  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Flashing

To flash your controllers, you need QMK. So follow the [QMK setup tutorial](https://docs.qmk.fm/#/newbs_getting_started).  
Then open a terminal and move to the chew default keymap folder.  

`cd ~/qmk_firmware/keyboards/chew/keymaps/default`

To compile and flash, use the command:  

`qmk compile && qmk flash`

If it's the first time you're flashing your controller, maintain the **boot** button and plug the usb cable in.  
Otherwise, press twice the **reset** button.  

The controller should appear in your file explorer.  
Click on it when the QMK command is waiting for the access.  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Handedness

To distinguish its left/right sides, Chew uses the [EEPROM](https://docs.qmk.fm/#/feature_split_keyboard?id=handedness-by-eeprom) method.
Move into the default keymap folder and flash both sides with these commands:

`qmk compile && qmk flash -bl uf2-split-left`  
`qmk compile && qmk flash -bl uf2-split-right`

As explained in the documentation, *"This method sets the keyboard’s handedness by setting a flag in the persistent storage"*.  
So you only have to use these commands one time.

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/hazelnuts.png?raw=true">
</div>
