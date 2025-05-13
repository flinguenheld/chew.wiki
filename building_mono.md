# Building

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/fox_brown.png?raw=true">
</div>

## Print the pcb

Download the gerber file [here](https://github.com/flinguenheld/chew/releases/tag/v0.1).

You can order your PCBs with [JLCPCB](https://jlcpcb.com/) or [PCBWAY](https://www.pcbway.com/).  
Unfortunately, you can't order less than five PCBs (this is the reason why the splitted chew PBC is reversible).  
Drop the .zip in their website, select these options and keep the others on default:

| | |
| -------- | ------- |
|PCB Qty | 5 |
|Different Design | 1 |
|PCB Thickness  | 1.6 |
|Via Covering  | Tented |
|Remove Order Number | yes |
|PCB Color | your choice |
|Surface finish | your choice |

(The most beautiful is blue + ENIG)  
Pay and wait.

[![Chew mono](https://live.staticflickr.com/65535/53759239677_26f98cf320_o.jpg)](https://live.staticflickr.com/65535/53759239677_26f98cf320_o.jpg)  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/sausages.png?raw=true">
</div>

## Soldering

### Prerequisites

You can use a flux pen to make it easier and a bottle of isopropyl alcohol to clean it.  
I used my solder pen at 330°C, don't forget the hottest part of the pen is not the peak so use it with tilt and always moist.  
And to desolder, use a good solder sucker like [this one](https://www.engineertools-jp.com/ss02).  

[![Chew mono](https://live.staticflickr.com/65535/53760476109_0d6049315e_b.jpg)](https://live.staticflickr.com/65535/53760476109_0d6049315e_b.jpg)  

### Diodes

Let's start with the diode, there is one per switch.  
Be very careful with the orientation !  
There is a line on the diode which has to be in the same side than the line drawn on the PCB.  
⚠️ Orientation varies according to the switch. ⚠️  

[![Chew mono](https://live.staticflickr.com/65535/53759239787_df20e77bf1_o.jpg)](https://live.staticflickr.com/65535/53759239787_df20e77bf1_o.jpg)  

Now for each diodes:

- Apply some flux (all the time, it really helps).  
- Add some iron on your solder pen.  
- Maintain the diode with tweezers.
- Put the solder pen on the pad until the iron has melt.
- Check the diode position and restart if necessary.
- Solder the other side.

[![Chew mono](https://live.staticflickr.com/65535/53760476099_73daf767a7_b.jpg)](https://live.staticflickr.com/65535/53760476099_73daf767a7_b.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760348753_05973fbc79_o.jpg)](https://live.staticflickr.com/65535/53760348753_05973fbc79_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760476079_5316de705c_b.jpg)](https://live.staticflickr.com/65535/53760476079_5316de705c_b.jpg)  

### MCU

#### Sockets

The best choice for the controllers is to use sockets.  
If you have any doubts, trust me or read this article on [splitkb](https://docs.splitkb.com/hc/en-us/articles/360011091759-Why-would-I-want-to-socket-my-microcontroller).

Cut and insert them in their holes.  

[![Chew mono](https://live.staticflickr.com/65535/53760348583_bce9fbb98c_o.jpg)](https://live.staticflickr.com/65535/53760348583_bce9fbb98c_o.jpg)  

Then use tape to maintain the position.  
Try to keep it as vertical as possible.  
 
[![Chew mono](https://live.staticflickr.com/65535/53759239592_f5ca6527a6_b.jpg)](https://live.staticflickr.com/65535/53759239592_5dcc22dcf1_o.jpg)  

Turn the PCBs over, apply some flux and solder all the pins.  

[![Chew mono](https://live.staticflickr.com/65535/53760141131_b0247b3851_b.jpg)](https://live.staticflickr.com/65535/53760141131_ce446cf4ed_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760557670_1a890923f1_b.jpg)](https://live.staticflickr.com/65535/53760557670_55467a73b7_o.jpg)  

Once it's done, turn the PCBs over again and use a needle to break through the tape on each hole.  

[![Chew mono](https://live.staticflickr.com/65535/53760476039_156d724811_b.jpg)](https://live.staticflickr.com/65535/53760476039_d6a305a052_o.jpg)  

Now, stay cool and insert a pin in all the sockets.  
Do it gently with the flat side of your nail. (you'll probably fail several of them 😅)  

[![Chew mono](https://live.staticflickr.com/65535/53759239737_e9dd779635_b.jpg)](https://live.staticflickr.com/65535/53759239737_92cb8a8e79_o.jpg)  

#### MCU

It's recommanded to flash the controller once before soldering.  
See the [Firmware flashing section](https://github.com/flinguenheld/chew/wiki/firmware) to do it.  
Then place it as picture below.  

[![Chew mono](https://live.staticflickr.com/65535/53759239672_f4441b5824_b.jpg)](https://live.staticflickr.com/65535/53759239672_9794c4ae10_o.jpg)  

Maintain pressure on the controller and solder all its pins.

[![Chew mono](https://live.staticflickr.com/65535/53759239657_3c5cd1199f_b.jpg)](https://live.staticflickr.com/65535/53759239657_26564d0517_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760141216_7b91d1ebec_b.jpg)](https://live.staticflickr.com/65535/53760141216_ac7ea7cbcc_o.jpg)  

#### Remove

Once again, for this step, stay calm and remove the controller gently.  
Try to pull it vertically all the time.  
(that's ok if some pins are bent)  
Remove the tape but don't reattach them right now.  

[![Chew mono](https://live.staticflickr.com/65535/53759239637_24e95c0596_b.jpg)](https://live.staticflickr.com/65535/53759239637_24e95c0596_b.jpg)  

### Buzzers

Yes, you can add buzzers on the Chew (from version 0.2)!  
This [piezo buzzer](https://files.keeb.supply/products/piezobuzzer/datasheet.pdf) doesn't have any side so choose the orientation that you prefer.  
Then:  
  - Flip the PCB to work on the back side.
  - Add some flux.
  - Add a little bit of solder iron on one pad.
  - Then, maintain the buzzer with a pair tweezers while you re-melt the solder iron on the pad.
  - Solder the other pad.
  - Solder the first one again to make it neat.

![chew](https://live.staticflickr.com/65535/54517198258_8d54d69c79_o.jpg)
![chew](https://live.staticflickr.com/65535/54517287645_43bc62457e_o.jpg)
![chew](https://live.staticflickr.com/65535/54517287640_abb6d9506a_o.jpg)

### Hotswap sockets

The PCBs allow you to solder your switches or use hotswap sockets (be careful to buy the Choc V1).  

As usual, apply some flux, put the hotswap in place, insert your pen in one side and add some iron.  
Maintain the socket in position with your finger while the iron is still liquid.  
And do that 68 times.  

[![Chew mono](https://live.staticflickr.com/65535/53760557790_8de4fecd9c_b.jpg)](https://live.staticflickr.com/65535/53760557790_fed70e564f_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760557780_4e76b654d8_b.jpg)](https://live.staticflickr.com/65535/53760557780_01109c0427_o.jpg)  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/sausages.png?raw=true">
</div>

### Shower

Time to wash !  
Remove all the flux and iron spots with a toothbrush and the isopropyl alcohol.  
Scrub and don't forget the controllers !

[![Chew mono](https://live.staticflickr.com/65535/53760141186_8c5c1640c0_b.jpg)](https://live.staticflickr.com/65535/53760141186_6db9608e42_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760475969_53fe6c61fe_b.jpg)](https://live.staticflickr.com/65535/53760475969_22a8091c85_o.jpg)  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/sausages.png?raw=true">
</div>

## Backplates

You can use your PCBs as they are or mount the beautiful backplate 🤩.  
This part is up to you, I personally found a compromise with:

- 8mm screws ø2
- 2mm bolts
- 1.6mm bolts
- 4mm EVA foam

![Chew mono](https://live.staticflickr.com/65535/53680986677_ca7ac68678_o.jpg)  

Without the hotswap sockets, it's probably possible to use a 2mm EVA foam. 😗  

[![Chew mono](https://live.staticflickr.com/65535/53759239792_130dec9176_b.jpg)](https://live.staticflickr.com/65535/53759239792_cb24fba37f_o.jpg)  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/sausages.png?raw=true">
</div>

## Switches

Insert the controllers, switches and keycaps !  

[![Chew mono](https://live.staticflickr.com/65535/53759239547_cec0a62ae8_b.jpg)](https://live.staticflickr.com/65535/53759239547_1b9540061d_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760348553_44574d223b_b.jpg)](https://live.staticflickr.com/65535/53760348553_b082d313d2_o.jpg)  
[![Chew mono](https://live.staticflickr.com/65535/53760557665_2a77e6368c_b.jpg)](https://live.staticflickr.com/65535/53760557665_c3ab2f5551_o.jpg)  

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/sausages.png?raw=true">
</div>
