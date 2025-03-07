# Firmware

💡 *I recommend using the gemini controller with the split version because it includes a VBus detection.*

## Rusty Chew

I've written a firmware in rust so if you're a rustacean, feel free to fork it and add some hacks -> [rusty chew](https://github.com/flinguenheld/rusty_chew)

You can also use it directly, follow the explanations on the readme and open the file *[src/layouts](https://github.com/flinguenheld/rusty_chew/blob/main/src/layouts.rs)*.  
With this file, you can add/modify layers, combos and the leader key combinations.


<div align="center" style="margin: 30px;">
  <img width="100px" src="https://github.com/flinguenheld/rusty_chew/blob/main/images/crab_coffee.png?raw=true">
</div>


## QMK

Chew also runs on [QMK](https://qmk.fm/).  
You can see my keymap [here](https://github.com/flinguenheld/chew_keymap?tab=readme-ov-file) and use it to create yours.  

### Flashing

To flash your controllers, you have to install QMK. So follow the [QMK setup tutorial](https://docs.qmk.fm/#/newbs_getting_started).  

I'm waiting for the merge of my PR in QMK so today you have to use [my fork](https://github.com/flinguenheld/qmk_firmware_flo) and the branch **Chew_folders**.

```
    git clone https://github.com/flinguenheld/qmk_firmware_flo
    git checkout Chew_folders
```

Then move into one of this folders :  

```
    cd ~/qmk_firmware_flo/keyboards/chew/split/keymaps/
    cd ~/qmk_firmware_flo/keyboards/chew/mono/keymaps/
```

Press twice the **reset** button or maintain the **boot** button and plug the usb cable in, the controller should appear in your file explorer.  
And use this command :

```
    qmk compile && qmk flash
```

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

### Handedness (split version)
Open the *config.h* file.

#### Gemini controller
If you use the gemini controler, use the Vbus option which is on the [pin #19](https://docs.keeb.supply/0xcb-gemini/guide/#split-capability).  
The master will be those which is connected with the usb cable.
```
#define USB_VBUS_PIN GP19
  
```
#### RP2040-zero controller

This controller doesn't have a Vbus option so to distinguish who's the master/slave side, you have two options with both pros and cons:

##### SPLIT_USB_DETECT

*(This is the default method)*  
QMK detects automatically which controller is the master on boot (the one which is plugged-in).  

###### Caveat:
On cold computer boot, the keyboard start could fail even if the watchdog is enabled *(it is enabled by default)*.  
In this case, you can increase the split timeout value:   

```
// Default 2000
#define SPLIT_USB_TIMEOUT 8000
```

Try to find a value which works for you.  
Unfortunately, due to this, you may not be able to access the bios.  

##### VBUS style

This method uses a pin which is active only on one side.  
The master role is static.

Add these lines in your **config.h** :

```
#undef SPLIT_USB_DETECT
// On the left --
#define USB_VBUS_PIN GP10
// Or on the right --
// #define USB_VBUS_PIN GP12
  
```
###### Caveat:
This method works as well, however you won't be able to use your keyboard with the slave plugged-in.

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/hazelnuts.png?raw=true">
</div>
