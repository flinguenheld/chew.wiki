# Building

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

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682076133_345af256db_o.jpg">
</div>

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

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682076138_9c4ce3f8b3_o.jpg">
</div>

Apply some flux and put your solder pen on the largest pad part (with tilt!).  
Then add some solder iron on the smallest pad part.  
Do it on both PCBs.

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986627_942d13c113_o.jpg">
</div>

### MCUs

#### Sockets

The best choice for the controllers is to use sockets.  
If you have any doubts, trust me or read this article on [splitkb](https://docs.splitkb.com/hc/en-us/articles/360011091759-Why-would-I-want-to-socket-my-microcontroller).

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986602_7a7e5663b5_o.jpg">
</div>

Cut and insert them in their holes.  
Then use tape to maintain the position.  
Try to keep it as vertical as possible.  
 
<div align="center">
  <img src="https://live.staticflickr.com/65535/53682215084_e6549ce5dc_o.jpg">
</div>

Turn the PCBs over, apply some flux and solder all the pins.  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53681851601_213bcabe87_o.jpg">
</div>

Once it's done, turn the PCBs over again and use a needle to break through the tape on each hole.  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682308890_76a5754d5f_o.jpg">
</div>

Now, stay cool and insert a pin in all the sockets.  
Do it gently with the flat side of your nail. (you'll probably fail several of them 😅)  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986572_1724437f10_o.jpg">
</div>


#### MCUs

It's recommanded to flash the controllers once before soldering.  
See the [Firmware flashing section](https://github.com/flinguenheld/chew/wiki/firmware) to do it.  
Then place them as picture below.  


<div align="center">
  <img src="https://live.staticflickr.com/65535/53681851626_8ab49713ef_o.jpg">
</div>

Maintain pressure on the controller and solder all its pins.

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682215109_a98066d47f_o.jpg">
</div>

#### Remove

Once again, for this step, stay calm and remove the controllers gently.  
Try to pull it vertically all the time.  
In fact it's almost impossible, so some pins are going to be bent, it's ok though.  
Remove the tape but don't reattach them right now.  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986657_84d7c43e69_o.jpg">
</div>


### Jacks

The hardest part is done, now place the jacks in their holes, maintain them with some tape if needed and solder them.  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986562_5dca837b4b_o.jpg">
</div>
<div align="center">
  <img src="https://live.staticflickr.com/65535/53682215054_4b57f26ef9_o.jpg">
</div>


### Hotswap sockets

The PCBs allow you to solder your switches or use hotswap sockets (be careful to buy the Choc V1).  

As usual, apply some flux, put the hotswap in place, insert your pen in one side and add some iron.  
Maintain the socket in position with your finger while the iron is still liquid.  
And do that 68 times.  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682076113_0bfa7c0148_o.jpg">
</div>

<div align="center">
  <img src="https://live.staticflickr.com/65535/53681851631_38db943853_o.jpg">
</div>

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682076098_72ef11b745_o.jpg">
</div>

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

### Shower

Time to wash !  
Remove all the flux and iron spots with a toothbrush and the isopropyl alcohol.  
Scrub and don't forget the controllers !

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682308900_6c29159e9a_o.jpg">
</div>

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

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986677_ca7ac68678_o.jpg">
</div>

My purpose was to have the [tenting puck](https://splitkb.com/collections/keyboard-parts/products/tenting-puck) slightly above the plate.  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53680986682_0b4f58342e_o.jpg">
</div>

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682076153_e241d4c624_o.jpg">
</div>

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682308995_6164645e4b_o.jpg">
</div>

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682308990_dda30867cb_o.jpg">
</div>


<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/carrots.png?raw=true">
</div>

## Switches

Insert the controllers, switches and keycaps !  

<div align="center">
  <img src="https://live.staticflickr.com/65535/53682215059_a8ccbcbfd3_o.jpg">
</div>
<div align="center">
  <img src="https://live.staticflickr.com/65535/53682308865_ce37a2623e_o.jpg">
</div>
<div align="center">
  <img src="https://live.staticflickr.com/65535/53681851586_c9fab11855_o.jpg">
</div>

<div align="center" style="margin: 30px;">
  <img src="https://github.com/flinguenheld/chew/blob/main/images/hazelnuts.png?raw=true">
</div>
