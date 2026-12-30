# Patch notes

## v0.2.9

_30 December 2026_

Wrong wiring now breaks the part: the app names the cause, and the replacement goes on the bill. Every suggestion on the Cost page has a button that does it, and prices show, with a sign and a colour, which come from a shop and which are approximate.

### New

- **Wrong wiring breaks the part.** A 24 V coil on 230 V burns out, or the contactor stays welded and the motor will not stop. The same goes for power supplies, PLCs, modules, sensors, lamps, safety relays and drives that get more volts than they stand.
- **What burned, why, and a Replace button.** "Why?" opens by itself and names the cause; the part turns black in the scene. The project remembers what was broken.
- **A motor without PE** gives a warning when it starts; a button begins the missing wire.
- **Cost:** every suggestion now has a button that does it, parts and wires included, with its price and a way back
- **Cost:** prices show what they rest on (shop price, approximate, replacement, broken, no price), with a sign and a calm colour
- **Cost:** broken parts and their replacements are listed and counted in the total, also in the exported lists
- **Workshop:** a wire that is too thin, a wrong protection setting or a missing emergency stop shows up while you work, with the button that repairs it
- Forces in kN or tonnes, chosen in Settings: live values, charts, winch size and the desk screen.

### Better

- "Why?" sees a short on 24 V: which supply, which wire, between which terminals; its button removes the wire.
- "Why?" sees an overloaded supply: the current asked for and the rating.
- "Why?" no longer suggests the mains for a 24 V PLC, sensor or lamp.
- The panel test no longer ticks the supply when it gives 0.1 V.
- A soft starter is suggested for each motor that has none; the starting current of a motor no longer counts as a wire that is too thin
- The project trial names the part that would break and the reason.

### Fixed

- With the "New wire" sheet open, touching another terminal now moves the end of the wire there.
- "Add a PLC" now lists PLCs, not relays.
- Texts cut on a 1440 × 900 laptop.
- The tour no longer skips a number and stays open when the window is resized.
- The M key is now in the list of shortcuts.
- The search and the outline of the chosen part no longer stay when another project opens.

## v0.2.8

_30 December 2026_

The Plug-ins page is new: each plug-in has a long box with its equipment sliding through, you can try it step by step before getting it, then switch it on and off. A plug-in now really brings its own parts.

### New

- New Plug-ins page: Winches, Pumps, Motors, Siemens S7, each with drawings made from the 3D models in the app
- Try: a ready installation opens in the workshop, the app lights up what to press and waits until you did it; nothing is saved
- Get, then an on/off switch: the parts of a plug-in that is off cannot be added, but finished projects always open and run
- A preview window: what the plug-in contains and what you can do with it

### Better

- The PLC plug-in is now called "Siemens S7" everywhere
- The electronic 24 V protection is now a basic part, so the 24 V supply circuit needs no plug-in
- A ready circuit with parts from a plug-in says which one

## v0.2.7

_30 December 2026_

The library grew from 123 to 200 parts, and every part now knows where it comes from: it is either basic, so always in the app, or brought by a plugin. All pages outside a project share one header, and the sliding pictures move more calmly.

### New

#### 77 new parts, 200 in total
Each one has a 3D model at catalogue size, a price, technical data, its inner circuit and practical advice: how to choose it, what fails, how to test it. 19 kinds of parts are completely new.
- **Protection:** RCBO, 300 mA residual current device, 63 A isolator, 160 A NH fuse switch, 160 A main breaker, rotary motor breakers up to 65 A
- **Switching:** 38, 50 and 95 A contactors, a contactor and relays with a 230 V coil, a Siemens contactor, Schneider and Finder time relays
- **Drives:** 1.5, 5.5 and 18.5 kW frequency drives, 5.5 and 15 kW soft starters
- **PLC and network:** CPU 1515-2 PN, 1212C and 1215C, narrow input and output modules, a fast analogue module, switches with 5 and 8 ports
- **Supplies and distribution:** Siemens and Mean Well supplies, a 100 VA transformer, 160 and 250 A distribution blocks
- **Operator stand:** black and yellow buttons, a black mushroom button, emergency stop with key, key and long-handle selectors, white and blue lamps, a buzzer
- **Inside the cabinet:** heater, thermostats for heating and for a fan, lamp, socket
- **In the field:** M8, M12 and M30 inductive sensors, capacitive, photoelectric, fork and ultrasonic sensors, door switch, foot switch, pressure switch, plunger and lever limit switches, air and water valves, horn, beacon

#### The new parts work in the simulation, they are not just drawings
- The thermostat switches the cabinet heater on and off
- The door switch cuts the 24 V when the door opens: horn, beacon, buzzer and valve lose their supply
- The contactor with a 230 V coil pulls in only at its own voltage
- The new sensors put out 24 V, so they wire straight to a PLC input
- Thermostat, pressure switch and door are operated by hand, from the details of the part

#### Every part shows which plugin it comes from
Basic parts are always in the app. Larger or more special ones come from plugins and carry a small mark in the corner of the picture, a drum, a pump, a motor or a PLC, both in the Library and in the Add list. The part's sheet says it in words too.
- **Basic, 118 parts:** everything a direct start up to 4 kW needs, with its cabinet, buttons, lamps and sensors
- **Motors, 50 parts:** motors and drives from 5.5 kW up, large contactors and protections, auxiliary contacts, soft starters, the star-delta relay
- **PLCs, 19 parts:** S7-1200, S7-1500, their modules, operator panels, network switches
- **Winches, 8 parts:** the winch, the hydraulic unit, joystick, load pin, encoder, braking resistor
- **Pumps, 5 parts:** the pump, its fittings, float switch, pressure switch, water valve

#### A "where from" filter in the Library
Pick a plugin to see only its parts, or pick the basic ones. It works together with category, maker and search.

### Better

#### One header on every page outside a project
Home, Plugins, SCADA, Projects, Settings and the schematic page have the same buttons, in the same place, with the same look. A line marks the open page.

#### The projects on the start page move more calmly
- A picture stays for 8 seconds instead of 5, and slides more slowly
- The pause button is gone: the pictures always move by themselves
- With animations turned off in Settings, two small arrows appear on a laptop and you turn the pages yourself

### Fixed

- In the Add list, on a laptop, parts lost their pictures after a search
- The time relay showed "NaN ms" on its sheet
- On small drives the power rating was hidden under the operator panel

## v0.2.6

_29 December 2026_

**New**
- A new start page: the last project in a wide box, with Plugins, SCADA and Projects below it, on a background drawn like a circuit board
- Your projects pass one by one in the Projects box; a button stops them

**Better**
- New neutral colours in the whole app: white, greys and one petrol accent; the dark theme is a blue grey
- In the workshop the floor has its own colour, and the background follows the theme
- Find the fault: a missing wire can be pointed at by touching its two terminals, or picked from the list of the part, now on a laptop too
- Find the fault: at the end the faulty wire or part pulses red, instead of the large rings

**Fixed**
- Pointing at a part with a missing wire answered that it was good; now it says the part is good and asks about its wires
- Floor cables no longer pass through the machine, the foot of the operator stand or each other; they climb beside the machine to its terminal box

**Good to know**
- Not tried yet on a real phone or on Windows 10
- With very many cables in a narrow panel, they still touch under it, where they come out
- The short film still shows the old look

## v0.2.5

_29 December 2026_

**New**
- Find the fault hides five kinds of faults: a broken wire, a missing wire, a wire on the wrong terminal, a burnt part, or a wrong part (NC instead of NO, 230 V instead of 24 V, a protection that is too small)
- Select a wire to see its whole route, through ducts and cables, with the terminals named at both ends; wires can be selected straight in the scene
- Double-clicking a `.mechatory` file opens the project in the Windows program
- Settings, Updates, in the Windows program: see the version, look for a new one and start it from there; automatic updates can be turned off

**Better**
- Faults have their own tab on the right; the panel below keeps the log of what tripped
- Hints ask questions instead of giving the answer; the exact measurements appear only in the report
- A broken wire is easy to see, with its ends apart and the copper showing
- Point at a part to read its label
- If a new version does not start, the program says so and the old one opens again

**Good to know**
- A project opened by double click comes in as a copy: changes are saved in the program, not in the file
- Not tried yet on a real phone or on Windows 10
- The Windows program is still being tried by its author; there is no public download yet
- The version numbers were redone: this version was called 0.6.0 for a few minutes

## v0.2.4

_29 December 2026_

**New**
- A start page: your last project in a large panel, with plug-ins, SCADA and projects beside it
- Inside a project, Home, the name and the state stay on top of every page; Workshop, Library, Data, Links and Cost are tabs
- Settings: light, dark or system theme, animations on or off
- Mechatory also runs as a Windows program: one file, no installer, no internet needed. It shows its version and updates itself
- Find the fault works on the phone too: operate, measure, then pick the wire from a list

**Better**
- The 3D scene is lighter, most of all the winch: about a quarter less time per picture
- On a weak computer the scene lowers its own detail until it runs smoothly, and restores it when it can
- Uses far less power when nothing moves, and nothing is simulated while you are on the start page
- Large installations are computed 25–40% faster, with the same results
- The report of Find the fault stays on screen until you press Done
- On the phone, Links and Cost are one touch away
- Project pictures no longer have a background

**Fixed**
- On the phone, a finger placed beside a thin wire now finds it in Find the fault
- Costs: the labour bar no longer runs over the text when the hourly price goes up

**Good to know**
- What says "coming soon" is not there yet: SCADA, the plug-in pages, accounts and part of the settings
- Not tried yet on a real phone, on Windows 10 or with a weak graphics card
- The Windows program is still being tried by its author; there is no public download yet

## v0.2.3

_29 December 2026_

**New**
- The app has its name: Mechatory. The short film carries it too

**Better**
- Projects are saved as `.mechatory` files; the ones saved before still open

## v0.2.2

_29 December 2026_

**New**
- The app has its own colours, everywhere: the screens, the 3D scene, the pictures
- A short film: what it does today and what comes next

**Better**
- The hints in the search boxes are easy to read in the dark theme too

**Fixed**
- Prices in the parts library no longer break into three lines
- On the ESP32 page, a chart title could not be seen in the dark theme

## v0.2.1

_29 December 2026_

**New**
- Find the fault, on laptop: the app hides a fault and you look for it with the meter
- Three levels: easy, medium, hard
- Hints, and a report with the shortest way to the fault

**Better**
- While you search, the panel cannot be changed and nothing on screen gives the fault away

**Good to know**
- On the winch, hiding a fault can take a while the first time
- The phone version comes next

## v0.2.0

_28 December 2026_

**New**
- Meter: two probes, volts and ohms between any two terminals
- Pumping station: two pumps, float switches, a tank, rain and seven faults
- Star-delta starting, wired by the app, from 4 to 15 kW
- Wire by wire test: what happens if each wire breaks
- TwinLink: the link to TIA Portal through PLCSIM Advanced
- Timer relays and float switches; the library now has 123 parts

**Better**
- "Why does it not start?" answers for the part you ask about
- Less text on the projects page, and small buttons are easier to press on a phone

**Fixed**
- The operator stand had lost its leg
- The ESP32 page stopped working for the pumping station
- The 24 V supply stayed on without mains

**Not tried on real equipment yet**
- TwinLink with a real PLCSIM Advanced, the TIA Portal blocks, the ESP32 program

## v0.1.3

_26 December 2026, evening_

**New**
- "Why does it not start?": the app names the cause and offers the button that fixes it

**Better**
- A simpler start on a laptop: 34 buttons on screen instead of 70

## v0.1.2

_26 December 2026_

**New**
- Read a PDF schematic, then get the 3D panel and the parts list
- Separate layouts for phone and laptop
- An encrypted project file of its own, with or without a password
- Exports: PDF dossier, Excel lists, DXF mounting plate, PLC tags

## v0.1.1

_26 December 2026, night_

**New**
- Projects save themselves
- The usual circuits can be wired automatically
- One search for everything
- A short tour the first time you open the app

**Better**
- Matching terminals light up while you draw a wire

## v0.1.0

_25 December 2026_

**New**
- The first version: panel, operator stand and machine in 3D, wired by hand
- Simulation of the three-phase circuit, the motors and the drive
- A 40 kN winch, the first machine
- The parts library and the cost of the panel
- Starting code for TIA Portal and the ESP32, not tried on real equipment
