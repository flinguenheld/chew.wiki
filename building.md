# Building

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/squirrel_brown.png?raw=true">
</div>

## Print the pcb

Download the gerber file [here](https://github.com/flinguenheld/chew/releases/tag/v0.1).

The PCB is reversible, so you'll be able to build two keyboards with the minimum sold by [JLCPCB](https://jlcpcb.com/) or [PCBWAY](https://www.pcbway.com/).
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

![chew](https://live.staticflickr.com/65535/53682076133_345af256db_o.jpg)

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Soldering

### Prerequisites

You can use a flux pen to make it easier and a bottle of isopropyl alcohol to clean it.  
I used my solder pen at 330°C, don't forget the hottest part of the pen is not the peak so use it with tilt and always moist.  
And to desolder, use a good solder sucker like [this one](https://www.engineertools-jp.com/ss02).  

### Pads

To have the MCUs in the correct direction, solder all pads on the front side of the PCB.  

![chew](https://live.staticflickr.com/65535/53682076138_9c4ce3f8b3_o.jpg)

Apply some flux and put your solder pen on the largest pad part (with tilt!).  
Then add some solder iron on the smallest pad part.  
Do it on both PCBs.

![chew](https://live.staticflickr.com/65535/53680986627_942d13c113_o.jpg)

### MCUs

#### Sockets

The best choice for the controllers is to use sockets.  
If you have any doubts, trust me or read this article on [splitkb](https://docs.splitkb.com/hc/en-us/articles/360011091759-Why-would-I-want-to-socket-my-microcontroller).

![chew](https://live.staticflickr.com/65535/53680986602_7a7e5663b5_o.jpg)

Cut and insert them in their holes.  
Then use tape to maintain the position.  
Try to keep it as vertical as possible.  
 
![chew](https://live.staticflickr.com/65535/53682215084_e6549ce5dc_o.jpg)

Turn the PCBs over, apply some flux and solder all the pins.  

![chew](https://live.staticflickr.com/65535/53681851601_213bcabe87_o.jpg)

Once it's done, turn the PCBs over again and use a needle to break through the tape on each hole.  

![chew](https://live.staticflickr.com/65535/53682308890_76a5754d5f_o.jpg)

Now, stay cool and insert a pin in all the sockets.  
Do it gently with the flat side of your nail. (you'll probably fail several of them 😅)  

![chew](https://live.staticflickr.com/65535/53680986572_1724437f10_o.jpg)

#### MCUs

It's recommended to flash the controllers once before soldering.  
See the [Firmware flashing section](https://github.com/flinguenheld/chew/wiki/firmware) to do it.  
Then place them as picture below.  


![chew](https://live.staticflickr.com/65535/53681851626_8ab49713ef_o.jpg)

Maintain pressure on the controller and solder all its pins.

![chew](https://live.staticflickr.com/65535/53682215109_a98066d47f_o.jpg)

The pictures display the RP2040-zero controller, you can instead use the [Gemini controller](https://github.com/0xCB-dev/0xCB-Gemini) which includes a VBus detection.  
The soldering steps are the same except that you have to activate the [Vbus option](https://docs.keeb.supply/0xcb-gemini/guide/#split-capability).  
On the controller back, you have to solder a pad.  

![gemini](https://docs.keeb.supply/0xcb-gemini/guide/VBUS_hu7de4b04050e89850f041cb7497102189_2042133_1536x0_resize_q75_h2_box_3.webp)


#### Remove

Once again, for this step, stay calm and remove the controllers gently.  
Try to pull it vertically all the time.  
It's way easier with a universal spanner and a piece of fabric to protect the controller.  
Otherwise it's almost impossible to not bend some pins, it's ok though.  
Remove the tape but don't reattach them right now.  

![chew](https://live.staticflickr.com/65535/53680986657_84d7c43e69_o.jpg)

### Jacks

The hardest part is done, now place the jacks in their holes, maintain them with some tape if needed and solder them.  

![chew](https://live.staticflickr.com/65535/53680986562_5dca837b4b_o.jpg)
![chew](https://live.staticflickr.com/65535/53682215054_4b57f26ef9_o.jpg)

### Buzzers

Yes, you can add buzzers on the Chew!. On one or both sides (from version 0.2).  
This [piezo buzzer](https://files.keeb.supply/products/piezobuzzer/datasheet.pdf) doesn't have any side so choose the orientation that you prefer.  
Then:  
  - Flip the PCB to work on the back side.
  - Add some flux.
  - Add a little bit of solder iron on one pad.
  - Then, maintain the buzzer with a pair tweezers while you re-melt the solder iron on the pad.
  - Solder the other pad.
  - Solder the first one again to make it neat.

![chew](https://live.staticflickr.com/65535/54517287635_811c0e6bd2_o.jpg)
![chew](https://live.staticflickr.com/65535/54517198243_bb58e38957_o.jpg)
![chew](https://live.staticflickr.com/65535/54516934816_088ebbb268_o.jpg)

### Hotswap sockets

The PCBs allow you to solder your switches or use hotswap sockets (be careful to buy the Choc V1).  

As usual, apply some flux, put the hotswap in place, insert your pen in one side and add some iron.  
Maintain the socket in position with your finger while the iron is still liquid.  
And do that 68 times.  

![chew](https://live.staticflickr.com/65535/53682076113_0bfa7c0148_o.jpg)
![chew](https://live.staticflickr.com/65535/53681851631_38db943853_o.jpg)
![chew](https://live.staticflickr.com/65535/53682076098_72ef11b745_o.jpg)

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

### Shower

Time to wash !  
Remove all the flux and iron spots with a toothbrush and the isopropyl alcohol.  
Scrub and don't forget the controllers !

![chew](https://live.staticflickr.com/65535/53682308900_6c29159e9a_o.jpg)

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Backplates

You can use your PCBs as they are or mount the two beautiful backplates 🤩.  
This part is up to you, I personally found a compromise with:

- 8mm screws ø2
- 2mm bolts
- 1.6mm bolts
- 4mm EVA foam

![chew](https://live.staticflickr.com/65535/53680986677_ca7ac68678_o.jpg)

My purpose was to have the [tenting puck](https://splitkb.com/collections/keyboard-parts/products/tenting-puck) slightly above the plate.  

![chew](https://live.staticflickr.com/65535/53680986682_0b4f58342e_o.jpg)
![chew](https://live.staticflickr.com/65535/53682076153_e241d4c624_o.jpg)
![chew](https://live.staticflickr.com/65535/53682308995_6164645e4b_o.jpg)
![chew](https://live.staticflickr.com/65535/53682308990_dda30867cb_o.jpg)


<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Switches

Insert the controllers, switches and keycaps !  

![chew](https://live.staticflickr.com/65535/53682215059_a8ccbcbfd3_o.jpg)
![chew](https://live.staticflickr.com/65535/53682308865_ce37a2623e_o.jpg)
![chew](https://live.staticflickr.com/65535/53681851586_c9fab11855_o.jpg)

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/hazelnuts.png?raw=true">
</div>
