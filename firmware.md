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

If it's the first time you're flashing your controller, hold down the **boot** button and plug in the usb cable.  
Otherwise, press the **reset** button twice.  

The controller should appear in your file explorer.  
Click on it when the QMK command is waiting for the access.  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Handedness

To distinguish who's the master/slave and its left/right sides, you have two options:

#### SPLIT_USB_DETECT

*(This is the default method)*  
QMK detects automatically which controller is the master on boot (the one which is plugged-in).  

The handedness can be defined with the [EEPROM](https://docs.qmk.fm/#/feature_split_keyboard?id=handedness-by-eeprom) method :  
Move into your keymap folder and flash both sides with these commands:

`qmk compile && qmk flash -bl uf2-split-left`  
`qmk compile && qmk flash -bl uf2-split-right`

As explained in the documentation, *"This method sets the keyboard’s handedness by setting a flag in the persistent storage"*.  
So you only have to do this once.

###### Caveat:
On cold computer boot, the keyboard start could fail even if the watchdog is enabled *(it is enabled by default)*.  
In this case, you can increase the split timeout value:   

```
// Default 2000
#define SPLIT_USB_TIMEOUT 8000
```

Try to find a value which works for you.  
Unfortunately, due to this, you may not be able to access the bios.  

#### VBUS

This method uses a pin which is active only on one side.  
The master detection and handedness are static.

Add these lines in your **config.h** :

```
#undef EE_HANDS
#undef SPLIT_USB_DETECT
// On the left --
#define USB_VBUS_PIN GP10
#define SPLIT_HAND_PIN GP10
// Or on the right --
// #define USB_VBUS_PIN GP12
// #define SPLIT_HAND_PIN GP12
  
```
###### Caveat:
This method works as well, however you won't be able to use your keyboard with the slave plugged-in.

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/hazelnuts.png?raw=true">
</div>
