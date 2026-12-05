# Tofu Dactyl v2 split keyboard

3d model files and build guide for the “Tofu Dactyl” style split ergonomic keyboard

<img width="300" alt="2 - second shot - wood palm rest b  alt" src="https://github.com/user-attachments/assets/54177dd3-2097-40f0-bd69-0532c32430cb" />

<img width="300" alt="1 - Cover shot 3parter a - no title" src="https://github.com/user-attachments/assets/6dbe602c-1ac4-4ca7-bc72-b08c73bbaa33" />

Youtube typing test with numbers and symbols, QWERTY layout:

[<img width="300" alt="Screenshot 2026-12-04 211435" src="https://github.com/user-attachments/assets/b2f50f6a-2076-4041-adfa-77fb96ba7180" />](https://www.youtube.com/shorts/okc6gdKXII8)


## Overview

A 3d-printed handwired split keyboard design, inspired by: 
- mech keyboards w/ minimalist designs like the KBDfans Tofu, Qwertykeys Neo, and Qi65. 
- split keyboards w/ curved keywell shapes like the Glove80 and various dactyl variants.

Meant to be used with palm rests, but a no palm-rest version is included. Compatible with low-profile Choc v1 & Choc v2 switches, and low-profile keycaps. The switch plate is mx-spaced. Rotary knobs and oled displays optional. 

> [!Note]
> Not compatible with standard MX switches, since any tall MX keycaps will collide with each other due to the curved switch plate.


#### Changelog: 

<details>
<summary>12/3/2026: v2 finished (latest)</summary>

- Separated switch plate from case body for easier handwiring and doing two-tone case colors
- Added separate accent strips
- Revised the overall design again in Fusion 360 for a more polished look
- Sticked with MX-spaced switch plate
- Provided full 3D model files this time (STL, STEP, DXF) + handwiring guide

</details>

<details>
<summary>6/14/2026: v1 finished (old)</summary>

- Made first version using Fusion 360 and Cosmos Generator Pro
- Switch plate and case body are one singular 3D model; less easy to handwire in
- Modeled the firmware mainly after the Sofle’s similar layout
- Incomplete 3D files provided; manually cut acrylic bottom plate
- I wouldn’t recommend v1 anymore, but you can check out the files in [Printables](https://www.printables.com/model/1752933-tofu-dactyl-v1-split-keyboard-case).

</details>

## Bill of materials:

<details>
<summary><b>Core electronics & switches 📋</b></summary>

| Component | Quantity | Notes / Specifications |
| :--- | :--- | :--- |
| **Choc v1 or Choc v2 switches** | 56 pcs | Low-profile mechanical switches |
| **Choc v1 or Choc v2 keycaps** | 56 pcs | 54x 1u size + 2x 1.25u–1.5u size for the big thumb keys |
| **Kailh 1350 hotswap sockets** | 56 pcs | Recommended, easier to solder wires onto these than soldering directly onto the switch’s pin legs. |
| **1N4148 diodes** | 56 pcs | Through-hole version |
| **RP2040 Type-C 16MB microcontroller** | 2 pcs | Or your preferred compatible Pro Micro MCU with a similar footprint so it fits in the tray. |
| **Male right angle pin headers** | 48 pcs | 2.54 standard pitch, enough pieces to fill the two microcontrollers. For standard dupont wires to plug into. |
| **PJ-320A TRRS jacks** | 2 pcs | 4-pole version |
| **TRRS cable** | 1 pc | |

</details>

<details>
<summary><b>[Optional] oled displays & rotary encoders 📋</b></summary>

| Component | Quantity | Notes / Specifications |
| :--- | :--- | :--- |
| **Rotary encoders** | 2 pcs | EC11 or EC12, 15–20mm tall |
| **Rotary knobs** | 2 pcs | recommended size approx. 16x16x11mm |
| **0.91" OLED displays** | 2 pcs | Optional; I2C screens (left and right halves) |

</details>

<details>
<summary><b>3D printed parts 📋</b></summary>

| Component | Quantity | Notes / Specifications |
| :--- | :--- | :--- |
| **Case & switch plate** | 1 pair | Left + right, 3D printed |
| **Bottom plate** | 1 pair | Left + right, either 3D printed using the provided STL files or acrylic sheet cut using DXF file |
| **MCU & TRRS trays** | 1 pair | Left + right, 3D printed |
| **Split palm rests** | 1 pair | Left + right, 3D printed or can use 3rd party like wood rests, faux leather etc., as long as similar dimensions with case. |

</details>

<details>
<summary><b>Handwiring & mounting hardware 📋</b></summary>

| Component | Quantity | Notes / Specifications |
| :--- | :--- | :--- |
| **22–24 AWG solid core copper wire** | 1–2 meters | For wiring the switch columns. Could also be stranded wire but columns won't move around so solid is fine |
| **standard Dupont wires** | ~50pcs of 15-20cm long dupont wires, pretty cheap and usually comes pre-made with various M-F, M-M, F-F options. Get in female+male pairs | For the wires that connect between the switch plate matrix and MCUs. They're usually stranded copper wire, which is easier to work with than solid core wire since these will bend around a lot inside the case. |
| **DuPont 12p housing shells**  double-row (2×6) version | 4 pcs | easier to plug/unplug the connection between switch plate and MCU |
| **Heat shrinks** | As needed | Optional, to help color code your wires. In my case it was yellow heat shrinks for column wires and blue heat shrinks for row wires. |
| **M2 hex brass standoffs** | 24 pcs | 4–6mm tall |
| **M2 screws** | 24 pcs | 6–8mm tall |
| **Rubber bumper feet** | 8–10 pcs | |
| **Tenting feet** | 1-2 pairs | Optional, generic adhesive laptop feet work fine. |

</details>

## Assembly guide (handwired)

Here’ a short TLDR clip **(1min 28sec)** of how the overall build process would look like and some test fitting:

  [<img width="300" alt="Screenshot 2026-12-04 211120" src="https://github.com/user-attachments/assets/e4fcc5a2-7ce1-4643-84d6-c6f66e1820bb" />
](https://www.youtube.com/shorts/ww9QH3xZyIE)

I went with a QMK VIAL-based wired rp2040 build. If you have your own preferred microcontroller and handwiring process, you can go straight to 3dprinting the needed parts and likely can skip a lot of the steps below. 

Prior experience with handwired keyboards is recommended. If it’s your first time, these are helpful sources I always come back to:

- [How to Build a Handwired Keyboard](https://www.youtube.com/watch?v=hjml-K-pV4E) by @joe_scotto 
- [Program & Wire: QMK on RP2040](https://ryanis.cool/cosmos/docs/qmk-rp2040/) by Cosmos Keyboards Docs
- Subreddit community [r/handwiredkeyboards](https://www.reddit.com/r/HandwiredKeyboards/) 

| 💡 **"Can I CNC machine the case?"** |
| :--- |
| I’ve only 3D-printed my keyboard builds, so this is uncharted territory for me. Seems technically possible, but you'll likely need to adjust the model’s clearances and make sure the metal won’t short any of your wiring. I’d suggest doing CNC for the simpler parts first, like the accent strips or just the bottom plate. |

#### 	Table of Contents:

	a. Parts selection and 3d-printing
	b. Sanding and painting (optional)
	c. Inserting the M2 standoff mounts
	d. Gluing the switches and how to replace them
	e. Soldering MCU and TRRS jack
	f. Wiring the columns and rows with a detachable matrix
	g. Mounting the OLEDs and encoders
	h. Mounting the palm rests
	i. Tenting (optional)

### a. Parts selection and 3d-printing

The 3D models are provided in STEP, STL, and some in DXF format. Note the STEP file shows only the left-side parts, but you’ll just need to mirror all of them in your CAD software to generate the right-sided parts.

#### Some part options:
- **Bottom Plate options:** 3D printed using the provided STL files, or have it laser-cut using the DXF files. Bottom plate has 3 variants:
	- bottom plate (left and right) w/ no palm rest
	- bottom plate (left and right) w/ 6.5cm depth palm rest
	- bottom plate (left and right) w/ 8.0cm depth palm rest 

<img width="200" alt="5 - bottom plate choices alt w label" src="https://github.com/user-attachments/assets/5bfa4d8e-332f-4f9d-8337-dc2fb56e5e61" />
<img width="200" alt="17 - rest vs no rest" src="https://github.com/user-attachments/assets/3b671f4a-19a3-4561-8df2-d062de165020" />

My build used the bottom plate w/ the 6.5cm deep palm rest since i got small hands, but if you have longer hands go with the 8.0cm deep version, which is also the standard depth for most pre-made palm rests. 

I also went with a laser cut clear acrylic bottom plate that's 2mm thick. You could do 3mm thick if you want a heavier-feeling build. 


> [!Note]
> If using the no-palmrest version, note the case's front lip might rub against your hand, especially when you reach for the toprow and you don't hover-type as much, or got small hands like me (see comparison pic above). 

- **Palm rest options**: 3D printed STL file included. Variants are:
	- Palm rest (left and right) at 6.5cm depth
	- Palm rest (left and right) at 8.0cm depth
	
	Alternatively you can use any 3rd party split palmrests you prefer as long as it matches the dimensions of the stl file. I went with a standard 65% keyboard palm rest that I cut in half with a mini handsaw.  

- **OLED cover:** DXF file provided to get this cut in clear acrylic at 1.5mm thickness. if you won’t be adding oled displays, you can cover up the switch plate using the OLED cover STL file.
- **Accent strips (optional):** Optional as these are purely cosmetic and has no functionality, but they add some nice contrast to the case look. These can either be:
	- 3D printed using the STL files (set to 1.5mm thickness).
	- Or use the DXF files to have this laser-cut at an even thinner material like brass/aluminum/styrene sheet.
	- even some colored sticker paper could work.

	<img width="200" alt="z_GITHUB WIP PHOTOS_a parts options - strips" src="https://github.com/user-attachments/assets/6e936357-c3f2-4eab-888d-4922647197e0" />

	My build used a 0.5mm thick styrene sheet i cut to shape.
The thinner the material, the more recessed the strips will look on
the case. Used thin double sided tape to slap them on the case. 

- **Switch plate Options:**
	- Switch plate (left and right) without encoder
	- Switch plate (left and right) with encoder

	<img width="200" alt="6 - switch plate choices" src="https://github.com/user-attachments/assets/a2e08f7f-119d-441c-a1a3-90c74a547147" />

### b. Sanding and painting (optional)

The case and switch plate (left and right halves) were all printed on budget PLA filament, so layer lines are very visible. Here’s how i reduced the lines:

<img width="200" alt="13 - case sandpainting work" src="https://github.com/user-attachments/assets/3c4b6426-03ae-45f6-860e-dd5e8aff824c" />
<img width="200" alt="z_GITHUB WIP PHOTOS_b sanding" src="https://github.com/user-attachments/assets/2b30a016-3d10-4a0c-bb6b-87cf9375e945" />

1. Sanded the case surfaces gradually with:
    - 200 → 600 → 1500 → 8000 grit.
3. Spraypainted the case with primer (matte black). 
4. Looked for surface imperfections. If so,
    - add epoxy/wood type filler as needed.
    - and repeat sanding until satisfied. 
6. Painted case body again with primer (gloss black). 
7. Painted over the primer with these chosen colors, applied with an airbrush:
    - matte dark green for switch plate.
    - satin chrome silver for case body.


### c. Inserting the m2 standoff mounts

Insert the M2 hex standoffs into all designated mounting points in the case body. On each case half, there are:
- **Top**: 4 mounting points for the switch plate.
- **Bottom**: 6 mounting points for bottom plate.
- **Inside**: 2 mounting points for the MCU tray.  

  <img width="200" alt="z_GITHUB WIP PHOTOS_c standoffs" src="https://github.com/user-attachments/assets/21d06a43-6e8b-4a47-ac8e-0f794472f2b0" />

If the m2 standoff doesn’t fit into the mounting holes easily, press it down very gently with a hot solder iron tip. It’ll heat up in a few seconds and will gradually slide in, melting the plastic around it, which conveniently acts as the "glue" too.


### d. Gluing the switches and how to replace them

Mounting your choice of choc v1 or choc v2 switches onto the switch plate without any glue is pretty snug, but if you have really tight-fit keycaps, the switches will come off easily along with the keycaps whenever you remove them. 
		
I suggest gluing all switches to the switch plate. For each switch I applied:
- a very small dab of superglue on just the **2** of the 4 sides of each switch.
- glue the two sides of the switch that are bare, not the sides with the top-housing's clips. 

<img width="200" alt="z_GITHUB WIP PHOTOS_d gluing switches" src="https://github.com/user-attachments/assets/229b9036-bc72-4ea4-9477-c7ca119a8f26" />
<img width="200" alt="z_GITHUB WIP PHOTOS_d gluing switches_screwdriver sample" src="https://github.com/user-attachments/assets/daf121a7-b17b-4fd9-81aa-62c7a2cfeb7b" />

| 💡 **“How to replace a superglued switch?”** |
| :--- |
If you need to replace a superglued switch with a new switch, you can surprisingly pop it out from the switch plate with some ease using the tip of a screwdriver and a hammer. 
	1. Set the switch plate upside down.
	2. Put the tip of the screwdriver on the butt of the switch.
	3. Place one hand on screwdriver’s handle, and other hand on hammer.
	4. Give the screwdriver’s handle/butt a quick thump with the hammer. 
	
	The downward force should immediately pop the old switch's glued sides right off. 
	A very janky process to "hotswap" just a single switch, but it does work. See sample photos above from an old build.  


### e. Soldering MCU and TRRS jack

**For the MCU:**
1. Solder right angle male pin headers to each of the mcu's pads.
2. Hotglue onto the 3d-printed tray.
  
**For the Trrs jack:** 
1. Hotglue onto the 3d-printed tray.
3. Solder 3 short dupont wires (~2cm length) to connect the trrs jack to their corresponding mcu pads.
	- **one end of the wire:** female dupont connector (plugs into the power/data/grd pin of mcu)
	- **the other end of the wire:** bare stripped wire (solder this onto the trrs jack's legs)

*The right angle pin headers isn’t a required step since you can just directly solder your wires onto the mcu, but highly recommended as a nice QOL. Plug/unplug any of your wires from the mcu without needing to resolder again.

<img width="200" alt="z_GITHUB WIP PHOTOS_e mcu tray prep 1" src="https://github.com/user-attachments/assets/8c8f62ec-4e0f-4966-a22e-b0dfbd785fd7" />
<img width="200" alt="z_GITHUB WIP PHOTOS_e mcu tray prep 2" src="https://github.com/user-attachments/assets/fb9c21da-ad6b-4aba-a2d1-c49c4a79a79b" />
<img width="200" alt="z_GITHUB WIP PHOTOS_e mcu tray prep 3" src="https://github.com/user-attachments/assets/1ba1eb50-ad92-4058-9393-cfa6b95fd048" />

| 💡 **Tip: Test fit the mcu tray in the case** |
| :--- |
| Test fit the tray in the case, and plug in some female dupont wires on the male headers. If the area near the wall feels a little tight for your fingers to plug/unplug the 90degree plugged wires, you can use a tweezer instead to gently insert the dupont wires. Or you can bend the headers to a ~45 degree angle with a plier to get more room. Just make sure you don’t bend the right-angle headers aggressively as it might peel off the soldered mcu pads. | 

### f. Wiring the columns and rows with a detachable matrix

Usually handwired builds solder the copper wire & diodes directly to the switch's pin legs. For this build I mounted some regular Kailh choc hotswap sockets to all switches, and soldered the copper wire from there. 

It doesn’t make the switches traditionally "hotswappable" (since we glued them to the plate in the earlier step), but soldering onto the sockets will:
- make handwiring the matrix way easier since we have a larger surface area to solder onto.
- create a “detachable switch matrix” that will allow us to:
	- reuse the wiring in other builds with a similar layout, or
	- replace the switches and/or switch plate easily without having to resolder the wiring matrix again. 

<img width="200" height="250" alt="Tofu Dactyl v2 Detachable matrix clip_12fps compression 18" src="https://github.com/user-attachments/assets/b22bff9a-bf21-4119-9ab5-a3366baff884" />

#### 1. Kailh choc hotswap socket prepping:

- Mount the hotswap sockets onto the switches.
- Bend the socket's silver pads upward with a tweezer. 

<img width="200" alt="z_GITHUB WIP PHOTOS_f wiring a prep socket" src="https://github.com/user-attachments/assets/fb2aca0f-ad3e-4e45-9b06-8193fca89b40" />

#### 2. Wiring the columns and rows:

- Insert the solid copper wire (for columns) and diode legs (for rows) into the open gap. 
- Bend the silver pad back down to "clamp" the wires in place, then solder.
- The resulted wiring would look like this:

<img width="200" alt="PXL_20261106_184225931 PORTRAIT ORIGINAL" src="https://github.com/user-attachments/assets/164c94c9-90a7-4bbe-9374-7e4e68aa071f" />

> [!Note]
> When soldering onto the hotswap socket silver pads, just make sure not to add too much solder that it seeps into the hole where the switch legs lie in. There's enough space to not get close to the switch legs. 

#### 3. Wiring the connection between switch matrix and MCU:

- Prep multiple ~15-20cm length dupont stranded wires to connect to our columns and rows in the switch plate.
  - **one end of the wire** = female dupont connector.
  - **other end of the wire** = bare stripped wire.
- Solder the bare strip-end of the wires to all columns and rows in the switch plate.
	- In my case its total 11 wires = 6 columns (the yellow-colored wires) and 5 rows (the blue-colored wires):

<img width="200" alt="z_GITHUB WIP PHOTOS_f 2" src="https://github.com/user-attachments/assets/40d91d4a-6d7c-46f2-85b8-1ee34defee91" />

- Then on the other end of these wires are the female dupont connectors:
	- Remove them from their 1p dupont shell by gently bending the plastic clamp upward w/ a tweezer or x-acto knife.
	- This will let you pull out the bare silver connector easily.
- Then re-house all of these silver connectors to a 12p dupont housing shell.
	- I used the double-row shell version (2×6 shell). 
	- they plug in pretty easily, and if you make a mistake you can take the connector out again anytime by bending the plastic clamp.  
	- **Note**: 1 of the 12 holes in the shell will be empty since we have only 11 wires.

<img width="200" alt="z_GITHUB WIP PHOTOS_f 3" src="https://github.com/user-attachments/assets/5eeedcf8-dba8-46ac-a659-6db2970f2dbe" />

> 💡Tip: i labeled the housing with a permanent marker to remind me which wire hole is column 0, row 0 etc.  


As for the OLED / Encoders, I used smaller 4p dupont housing shells.

The endresult would look something like this, where we have just **three main "plugs"** between the switch plate and case body: 
- the switch plate's big 12p plug
- the OLED screen's plugs
- the encoder's plugs

<img width="300" alt="PXL_20261130_143915238 PORTRAIT-2" src="https://github.com/user-attachments/assets/3ada3cfb-ed56-4f94-a0fd-75be1e2e71b8" />

You can definitely experiment with the connectors, like say, combine everything into a single big 24p housing shell, or use alternative connectors like **JST PH/ZH** etc. I just had tons of spare dupont wires and heatshrinks at the time so i went with that.   

Finally repeat the same 12p housing process, but for the MCU side this time:

<img width="200" alt="z_GITHUB WIP PHOTOS_f 5" src="https://github.com/user-attachments/assets/a96768f3-df4f-4ada-893c-b62a246d732a" />
<img width="200" alt="z_GITHUB WIP PHOTOS_f 4" src="https://github.com/user-attachments/assets/b02cb872-a0c9-436d-82ad-216bf77f8379" />

I used ~15-20cm length dupont wires again, where:
- **one end** = male dupont connectors this time
	- this plugs into the switch plate's female dupont plug. Re-house all into a 12p housing shell.
- **other end** = female dupont connectors
	- plugs into the right-angle pin headers we soldered onto the mcu in the previous step.
	- No need to re-house into a 12p shell; keep it as individual connectors.  

> 💡Tip: use colored heatshrinks to color-code your wires.


#### 4. Test fit the wired-up switch plate on the case body. 

At this point its best to do a quick test if the switch plate fits into the case with a screwed-on bottom plate.

<img width="200" alt="z_GITHUB WIP PHOTOS_f 6" src="https://github.com/user-attachments/assets/5188b095-fa7a-4e79-9fc0-02008c7a3493" />

Check that there's no out of place wires that could bulge out the bottom plate. You may need to experiment and rearrange the wires around. The dupont wires are sturdier than they look; you can really bend them around until it holds the angle you want.   

> 💡Tip: use cable ties to cable manage all the combined wires.

### g. Mounting the OLEDs and encoders

<img width="200" alt="z_GITHUB WIP PHOTOS_g encoder wip" src="https://github.com/user-attachments/assets/2a9a2da3-2ad6-44c4-9093-3a4ae0c4c19b" />
<img width="200" alt="z_GITHUB WIP PHOTOS_g oled wip" src="https://github.com/user-attachments/assets/ebbd6719-f9d8-4dc6-b8cc-880c2348444f" />

**Encoder:**
EC11 or EC12 encoders work just fine, recommended 15-20mm in height so its not too short. 
1. Bend the encoder's leg pins into a hook shape. 
2. Solder the ends of your copper wire into said hooks.
3. Hotglue/superglue the encoder into the designated mounting area.   

<img width="200" alt="Tofu Dactyl v2 Encoder test gif_12fps w compression12_freeconvert com" src="https://github.com/user-attachments/assets/d4ac3b10-4613-482e-b5ac-7f4e7d410204" />

> ⚠️ if you won't use encoders, use the non-encoder version of the switchplate STL. 

**OLED display:**
1. Solder the same right-angle male pin headers used for the mcu for the displays (optional but again highly recommended).
2. Hotglue the oled displays into the designated mounting area.
3. Snap the acrylic clear cover onto the switch plate. No glue needed its pretty snug. 

	Note the oled display doesn’t sit exactly flush against the surface of the switch plate, and is more recessed. A dxf file for the clear acrylic oled cover is provided, use 1.5mm thick clear black acrylic. Alternatively you could just buy any generic 1.5mm thick clear acrylic sheet from your local hobby store and cut it to size since its a straightforward rectangle shape.

> ⚠️ If you won't use oleds, you can 3d print the "Oled cover" STL file so it acts as the cover; use the same color filament as the switch plate's color. 


### h. Mounting the palm rests

1. Use the provided STL file palm rests
	- (or your own 3rd party palm rests with equivalent dimensions)
2. Mount the palmrests onto the bottom plate with either:
	- regular ol' double sided or vhb tape
	- industrial wood glue or equivalent
	- screw mounts 

I went with just drilling three holes under the wood palmrests and bottom plate to screw in some m2 screws. 

<img width="200" alt="z_GITHUB WIP PHOTOS_h palm rest focus" src="https://github.com/user-attachments/assets/a1fc3a73-1689-4a84-8760-f7ccffc2dd50" />


### i. Tenting (optional) 

I reckon most 3rd party tenting feet could work, as long as there's enough support to handle the full weight of **both** the keyboard and your hand resting against the palmrests.

<img width="200" alt="z_GITHUB WIP PHOTOS_i tenting sample" src="https://github.com/user-attachments/assets/1446b42b-7ebf-491d-80f8-e0205fedd0a0" />
 
I went with 4 total pcs of generic laptop stand feet you can find in amazon/aliex. 2 on each side.

## VIAL firmware (WIP)
I’ll share my uf2 files and source code when i get the time to clean it up. But for context I mainly based my handwiring matrix and rp2040 vial firmware on the Sofle keyboard’s firmware. 

The Sofle has a very similar 4x6 layout and thumb cluster + encoders and oleds, so I didn’t have to totally create code from scratch. 

## Future
12/2026: This is more of a personal one-off project, so I have no plans to make other variants for now (like a switch plate with a trackball/pad, use of flexi-pcbs, a wireless version with battery, or other layouts besides 4x6 etc). 

But feel free to edit the models to your use case in the meantime. There’s some extra space inside the case even after completing the build. 


## License
This open-source 3D model split keyboard case design is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. 

You are free to share, print, and remix these files for any purpose (even commercially), as long as you give appropriate credit and link back to this repository. See the [LICENSE](./LICENSE) file for full details.

