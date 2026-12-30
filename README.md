# Mechatory

Build an electrical panel in 3D, wire it, switch it on and see what happens, before anyone touches a real one.

[![Mechatory, the short film](images/film.jpg)](videos/mechatory-film.mp4)

> Early draft. The app runs in the browser, on a laptop or a phone. Its interface is in Romanian for now; English is planned.

![A mooring winch with its control panel and operator stand](images/winch.jpg)

## What you can do

- **Build** panels, operator stands and machines from a library of 200 parts
- **Wire** them freely, or let the app wire the usual circuits
- **Switch on** and watch currents, voltages, motors and protections react
- **Find out why** something does not start
- **Measure** between any two terminals, in volts or ohms
- **Read** a PDF schematic and turn it into a 3D panel with a parts list
- **See the cost** and what could be improved

![The parts library: every part has its 3D model, price and data](images/library.jpg)

Small marks show which plugin a part comes from; the basic parts are always there.

## Find the fault

The app hides a fault and tells you only what an operator would say. You press buttons, measure, and point at the broken wire or part.

![Looking for a hidden fault with the meter](images/hunt.jpg)

## Not only winches

Every branch of automation is a separate plugin. Winches, motors and pumps are in; conveyors are next.

![A pumping station with two pumps and a tank](images/station.jpg)

<p align="center"><img src="images/phone.jpg" width="280" alt="The pumping station on a phone"></p>

## What has not been proven yet

The links to TIA Portal and to the ESP32 board are written, but not yet tried on real equipment. Some prices are estimates.

## Versions

What changed in each version is in the [patch notes](PATCH-NOTES.md). A demo to download will come when the app is close to ready. This repository holds pictures, notes and videos; the source code is not public.

---

Made by Mirica Stefan-Alexandru, automation technician and computer science student. All rights reserved.
