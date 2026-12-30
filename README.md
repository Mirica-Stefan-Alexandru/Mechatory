# Mechatory

Build an electrical panel in 3D, wire it, switch it on and see what happens, before anyone touches a real one.

[![Mechatory, the short film](images/film.jpg)](videos/mechatory-film.mp4)

> Early draft, made for the PC. The interface is in Romanian for now; English is planned.

![A mooring winch with its control panel and operator stand](images/winch.jpg)

## What is new

Version 0.2.9, 30 December 2026:

- **Wrong wiring breaks the part.** Put 230 V on a 24 V coil and it burns out, or the contactor stays welded. The app says which part, why, and offers to replace it.
- **Mistakes cost.** Broken parts and their replacements go on the bill. Prices show, with a sign and a colour, which come from a shop and which are approximate.
- **Suggestions that do the work.** On the Cost page a button adds or changes the parts, wires included, with a way back. What cannot be done by itself says why.
- **A motor without earth** gives a warning, with a button that begins the missing wire.

![A contactor welded by a wrong connection, and the reason](images/burnt.jpg)

![The Cost page: what is certain, what is approximate, what was broken](images/cost.jpg)

Everything else that changed is in the [patch notes](PATCH-NOTES.md).

## What you can do

- **Build** panels, operator stands and machines from a library of 200 parts
- **Wire** them freely, or let the app wire the usual circuits
- **Switch on** and watch currents, voltages, motors and protections react
- **Find out why** something does not start
- **Measure** between any two terminals, in volts or ohms
- **Read** a PDF schematic and turn it into a 3D panel with a parts list
- **See the cost** and what could be improved

![The start page: the last project, the plugins and the other projects](images/start.jpg)

![The parts library: every part has its 3D model, price and data](images/library.jpg)

Small marks show which plugin a part comes from; the basic parts are always there.

## Find the fault

The app hides a fault and tells you only what an operator would say. You press buttons, measure, and point at the broken wire or part.

![Looking for a hidden fault with the meter](images/hunt.jpg)

## Not only winches

Every branch of automation is a separate plugin, which you can try step by step before you take it. Winches, pumps, motors and Siemens S7 are in; conveyors are next.

![The plugins page](images/plugins.jpg)

![A pumping station with two pumps and a tank](images/station.jpg)

## What has not been proven yet

The links to TIA Portal and to the ESP32 board are written, but not yet tried on real equipment. How much a part stands before it breaks is chosen by us, not measured. Some prices are estimates.

## Versions

What changed in each version is in the [patch notes](PATCH-NOTES.md). A demo to download will come when the app is close to ready. This repository holds pictures, notes and videos; the source code is not public.

---

Made by Mirica Stefan-Alexandru, automation technician and computer science student. All rights reserved.
