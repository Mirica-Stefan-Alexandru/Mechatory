# Patch notes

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
