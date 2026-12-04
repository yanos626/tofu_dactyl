# Tofu Dactyl v2 split keyboard
3d model files and build guide for the “Tofu Dactyl” style split keyboard

<img width="400" alt="2 - second shot - wood palm rest b  alt" src="https://github.com/user-attachments/assets/54177dd3-2097-40f0-bd69-0532c32430cb" />

<img width="400" alt="1 - Cover shot 3parter a - no title" src="https://github.com/user-attachments/assets/6dbe602c-1ac4-4ca7-bc72-b08c73bbaa33" />


## Overview

A 3d-printed handwired split keyboard case design, inspired mainly by: 
- mechanical keyboards with minimalist designs like the KBDfans Tofu, Qwertykeys Neo, and Qi65. 
- split keyboards with curved keywells like the Glove80, Kinesis Advantage, and various dactyl variants.

Meant to be used with palm rests, but a no palm-rest version is included. Compatible with Choc v1 & Choc v2 low profile switches, and low-profile keycaps. The switch plate is mx-spaced, not choc-spaced. Rotary knobs and oled displays optional. 

Not compatible with mx switches since any tall mx keycaps will collide with each other on the aggressively curved switch plate. 

### Changelog: 

<details>
<summary><b>12/3/2026: v2 finished (latest)</b></summary>

- Separated switch plate from case body for easier handwiring and doing two-tone case colors
- Added separate accent strips
- Revised the overall design again in Fusion 360 for a more polished look
- Sticked with MX-spaced switch plate
- Provided full 3D model files this time (STL, STEP, DXF) + handwiring guide

</details>

<details>
<summary><b>6/14/2026: v1 finished (old)</b></summary>

- Made first version using Fusion 360 and Cosmos Generator Pro
- Switch plate and case body are one singular 3D model; less easy to handwire in
- Modeled the firmware mainly after the Sofle’s similar layout
- Incomplete 3D files provided; manually cut acrylic bottom plate
- I wouldn’t recommend v1 anymore, but you can check out the files in [Printables](https://www.printables.com/model/1752933-tofu-dactyl-v1-split-keyboard-case).

</details>

## Bill of materials:


## Assembly guide (handwired)
I went with a QMK VIAL-based wired rp2040 build. If you have your own microcontroller and handwiring process, you can go straight to downloading the STL files and skip a lot of the steps below. 

Prior experience with handwired keyboards is recommended. If it’s your first time, these are helpful sources I always come back to:

- [How to Build a Handwired Keyboard](https://www.youtube.com/watch?v=hjml-K-pV4E), @joe_scotto 
- [Program & Wire: QMK on RP2040](https://ryanis.cool/cosmos/docs/qmk-rp2040/), Cosmos Keyboards Docs
- Subreddit community [r/handwiredkeyboards](https://www.reddit.com/r/HandwiredKeyboards/) 

Here’ a short tldr video clip of the overall build process:


https://github.com/yanos626/tofu_dactyl/blob/main/video%20clips/Github%20-%20tdv2%20full%20build%20process%20preview%20clip.mp4 


| 💡 **"Can I CNC machine the case?"** |
| :--- |
| I’ve only 3D-printed my keyboard builds, so this is uncharted territory. Seems technically possible, but you may need to adjust the model’s clearances and make sure the metal won’t short any of your wiring. I’d suggest doing CNC for the simpler parts first, like the accent strips or just the bottom plate. |


  
### a. Component selection and 3d-printing

### b. Sanding and painting (optional)

<img width="200" alt="13 - case sandpainting work" src="https://github.com/user-attachments/assets/3c4b6426-03ae-45f6-860e-dd5e8aff824c" />

<img width="200" alt="15 - case sandpainting work - strips stuff" src="https://github.com/user-attachments/assets/12e38f7f-17ba-4bf6-a647-2b9e378214eb" />

The case and switch plate (left and right halves) were all printed on budget PLA filament, so layer lines are very visible. Here’s how i reduced the lines:
1. Sanded the case surfaces gradually with:
- 200 → 600 → 1500 → 8000 grit.
3. Spraypainted the case with primer (matte black). 
4. Looked for surface imperfections. If so, repeat sanding until satisfied. 
5. Painted case body again with primer (gloss black). 
6. Painted over the primer with these chosen colors, applied with an airbrush:
- matte dark green for switch plate.
- satin chrome silver for case body.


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

