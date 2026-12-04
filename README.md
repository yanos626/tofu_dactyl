# Tofu Dactyl v2 split keyboard
3d model files and build guide for the “Tofu Dactyl” style split keyboard

[insert_main_cover_pics_1-2]

[insert youtube typing test hyperlink or upload 40sec clip directly]


## Overview

A 3d-printed handwired split keyboard case design, inspired mainly by: 
- mechanical keyboards with minimalist designs like the KBDfans Tofu, Qwertykeys Neo, and Qi65. 
- split keyboards with curved keywells like the Glove80, Kinesis Advantage, and various dactyl variants.

Meant to be used with palm rests, but a no palm-rest version is included. Compatible with Choc v1 & Choc v2 low profile switches, and low-profile keycaps. The switch plate is mx-spaced, not choc-spaced. Rotary knobs and oled displays optional. 

Not compatible with mx switches since any tall mx keycaps will collide with each other on the aggressively curved switch plate. 

### Changelog: 

**12/3/2026: v2 design done (latest)**

- separated switch plate from case body, for easier handwiring and doing two-tone case colors. 
- added separate accent strips 
- revised the overall design again in fusion360 for a more polished look
- sticked with mx-spaced switch plate .
- provided full 3d modelfiles this time (stl, step, dxf)

**6/14/2026: v1 design done (old)**
- made first version using fusion360 and cosmos generator pro.
- switch plate and case body are one singular 3d model; less easy to handwire in.
- modeled the firmware mainly after the Sofle’s similar layout.
- Incomplete 3d files provided; manually cut acrylic bottom plate.
- I wouldn’t recommend v1 anymore, but you can check out the files in [Printables](https://www.printables.com/model/1752933-tofu-dactyl-v1-split-keyboard-case).  

## Bill of materials:


## Assembly guide (handwired)
  
### a. 3d-printing the files

### b. Sanding and painting (optional)

### c. Inserting m2 standoff mounts

### d. Gluing the switches (recommended)

### e. Soldering MCU and TRRS jack

### f. Soldering columns and rows



### g. Mounting the OLEDs and encoders

Not much for this part. As any handwired build goes, hotglue is your friend.

[insert_pics of oled and encoder wips 1-2]

[insert_clip  of encoder turning! Not the gif i think kaya full clip?]

I went with supergluing the ec12 encoder onto the switch plate, and hotglue for the oled display since its more delicate tech. 

The oled display doesn’t exactly sit flush against the underside of the switch plate, so its a bit recessed. A point for improvement for a future version if i got the time. A dxf file for the clear acrylic oled cover is provided, use 1.5mm clear acrylic. Alternatively you could just buy any generic 1.5mm clear acrylic from your local hobby store and cut it to size yourself since its a straightforward rectangle shape.


[Note] if you don’t plan to add encoders, use the non-encoder version of the switch plate STL. 

[Note] if you don’t plan to add oleds, you can 3d print the oled cover STL; use the same color as the switch plate. 


### h. Mounting the palm rests

I went with generic wood palm rests i bought that’s meant for normal 65% mechanical keyboards. Which i then cut in half with a mini-saw you can get for $3 at your local hardware. 

[insert_palm rest focus and screws underneath]

I included the STL file of the palm rest so you have an idea of its dimensions. You can always just print the said STL file, or experiment with your own palm rest as long as it has similar dimensions so it matches the case. I’ve seen some make use of faux leather sheets on top of 3d printed rests; adding of weights inside, or using gel cushion palm rests, etc.

As for mounting the palm rests onto the bottom plate, I drilled some m2 sized holes underneath the wood and screwed them on. But I recon any strong glue or thin 3M tape will do.

[insert_your disclaimer on the no palm rests might rub against hands]

:explanation:


### i. Tenting (optional) 

Since the bottom plate is just a flat rectangle, just stick any 3rd party tenting feet underneath, as long as there’s enough support for it to handle the full weight of the keyboard and your hand resting against the palm rest.

[insert_tenting feet sample pic under bottom plate]
 
I went with 4 total pcs of generic laptop stand feet. 2 on each side.

## VIAL firmware (WIP)
Not available yet, but for context I mainly based my handwiring matrix and rp2040 vial firmware on the Sofle keyboard’s firmware. 

The Sofle has a very similar 4x6 layout with encoders and oleds so I didn’t have to create code from scratch. **I’ll share my uf2 files and source code soon when i get time to clean it up. 



## Future
12/2026: This is more of a personal one-off project, so I have no plans to make other variants for now (like a switch plate with a trackball/pad, use of flexi-pcbs, a wireless version with battery, or other layouts besides 4x6 etc). 

But feel free to edit the models to your use case in the meantime. There’s some extra space inside the case even after completing the build. 


## License
This open-source 3D model split keyboard case design is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. 

You are free to share, print, and remix these files for any purpose (even commercially), as long as you give appropriate credit and link back to this repository. See the [LICENSE](./LICENSE) file for full details.

