<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/banner.png">
    <img src="docs/media/banner.gif" alt="RoeCAD. Walk around a part before it exists." width="100%">
  </picture>
</p>

I got tired of opening a whole CAD program to answer one small question. RoeCAD answers it from beside Autodesk Fusion. Then it got a little carried away.

It works through a standalone desktop interface, along with your favourite AI companions.

I'm a Mac person, so it's made for the Mac first. The iPhone and the watch came along for the fun parts.

| Can I have it? | Made for | Tested |
|---|---|---|
| Not yet. This page shows what it does. There's nothing to download, and the source stays with me | A Mac with Apple silicon. Fusion, an iPhone and an Apple Watch are optional | On one Mac. The iPhone, watch and Fusion parts of the copy meant for others are bench only, or not tested yet |

Here's a demonstration of its salient features, in 2 minutes and without a sound. Press play:

https://github.com/user-attachments/assets/2c37495e-685e-4aaf-9fc7-10abdbf61e66

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/15-kitchen.jpg">
    <img src="docs/media/15-kitchen.webp" alt="A kitchen table in the morning, with a steaming mug and an apple. A phone comes in, and a tap puts a small steam boiler on the table at full size. A watch cuts the boiler open, and the view goes through the phone to its lid, its wall and the heater underneath" width="880">
  </picture>
</p>
<p align="center"><em>Kettle on a kitchen table. The kitchen is rendered in Blender, the buttons on the phone are the app's. Kettle doesn't exist either, which makes this easier.</em></p>

## What it does

**Stand the part in your room at full size,** through an iPhone. Slice it open, pull it apart, measure it.

**Turn the crown on an Apple Watch** and the cut moves through the model, with a click on your wrist for every part it meets.

**It checks a drawing against the model,** dimension by dimension, and points at the one that's out of date.

**Give it two versions of a part** and it paints the difference, with a number for how much.

| | |
|---|---|
| <img src="docs/media/02-compare.gif" width="440" alt="A round lid with eight blue pockets and a pink boss in the middle, beside a panel that says 4.5000 mm largest distance"> | <img src="docs/media/03-checks.png" width="440" alt="A list with two red findings: a transistor overlaps the cover by 20.9 cubic millimetres, and a drawing says 146 where the nearest size in the model is 148, the bolt circle"> |
| Rev A against Rev B. Blue is what went, red is what grew. | The drawing says 146. The model disagrees, politely. |
| <img src="docs/media/01-crown.gif" width="440" alt="An iPhone screen with a small steam boiler and an Apple Watch screen beside it. As the number on the watch falls, the front of the boiler is cut away and the inside appears"> | <img src="docs/media/04-walk-around.gif" width="440" alt="An iPhone screen: a small steam boiler on three legs turns, then its lid lifts off, the heater shows underneath, and it all goes back together"> |
| The watch cuts, the phone shows. This one is the app itself, in Apple's simulators. | Walk around it, then take it to bits. All 53 pieces have a name. |

**It works out which fits will jam** once the metal is as cold as liquid oxygen.

**Strap the watch to a real part and tap it with a mallet.** The phone shows you the frequencies it rings at.

**Several chats can share one Fusion.** One holds it, the others wait in line, and nobody edits anybody else's part.

The parts in the pictures belong to Kettle, a made-up rocket engine that runs on boiling water. 0.88 newtons of thrust. An apple weighs about one.

## The numbers

All of them on a MacBook Pro with M5 Pro and macOS 27.3, on 23 December 2026, unless a row says otherwise. Times are the middle of five runs.

| What | Value | How it was measured |
|---|---|---|
| Exact volume, area and inertia of an assembly | 0.6 s | Kettle, 53 bodies, 500 faces |
| Check the ten dimensions of a drawing | 0.9 s | The lid's PDF against its STEP file |
| Compare two versions of a part | 4.5 s | The two lids, at 133,784 points |
| Largest error of that comparison | 0.006 mm | 1,800 of those points against exact geometry. The side, in or out, was right every time |
| Send an assembly to the folder of the iPhone | 1.6 s, 1.1 MB | Kettle, 53 parts with their materials, middle of three runs |
| Tip of a steel beam, 100 x 10 x 10 mm, with 100 N on it | 0.2001 mm | 22,586 elements in CalculiX. The textbooks say 0.2000 without shear and 0.2015 with it |
| A 40 H7/g6 fit, steel 316 around Inconel 718 | 9 to 50 µm loose at 20 °C, 12.5 µm too tight to 28.4 µm loose at 90 K | ISO 286 and the expansion data of NIST, whose curves alone are good to about 6 µm here |

## What it can't do

1. It doesn't model for you. That still happens in Fusion, and Autodesk is rather good at it.
2. The copy meant for others is new. Its iPhone and watch apps have only run in Apple's simulators, which have no room to stand a part in and nothing to tap. Its Fusion link has only met a stand-in, and its add-in and its line to Autodesk's cloud haven't been tried yet. The copy I work with every day, which it was made from, has met most of the real things.
3. The drawing check reads sizes. It doesn't read tolerance frames yet. PDFs that come straight out of Fusion hold no text it could read, so for those it asks Fusion.
4. The tap test stops being useful at about 350 Hz, and the weight of the watch pulls a light part's notes down.
5. The phone and watch apps aren't in the App Store.
6. No Windows, no Android, no Intel Macs. Slicing knows exactly one printer, a Bambu Lab X2D.

## What leaves your computer

Nothing, unless you ask. All its checks pass with the internet blocked. Models you send to the iPhone travel through your iCloud Drive, your AI companion sees the answers it asks for, such as file names, sizes and findings, and if you connect Autodesk's cloud, RoeCAD talks to Autodesk with your sign-in.

## How it's made

A small Python program with nothing to install talks to your AI companion and hands the geometry to OpenCASCADE and gmsh, which run as a separate program. The Mac app shows one HTML page with three.js, and the iPhone and watch apps are written in Swift.

Made by Rohan Vimal at [Triple Point](https://triplepoint.one). The code was developed with Claude. Only one of us can walk around the part, though.

## Thanks

RoeCAD is a thin layer on top of a lot of good work by other people. None of them asked for it, and none of them is to blame.

| Who | What for |
|---|---|
| [Open Cascade](https://github.com/Open-Cascade-SAS/OCCT) | Open CASCADE Technology, the exact geometry under every number here |
| Adam Urbańczyk ([@adam-urbanczyk](https://github.com/adam-urbanczyk)), Bernhard Walter ([@bernhard-42](https://github.com/bernhard-42)) and the CadQuery community | [OCP](https://github.com/CadQuery/OCP), which lets Python talk to that geometry |
| Christophe Geuzaine and Jean-François Remacle | [Gmsh](https://gmsh.info), which makes the meshes. They wrote [a paper](https://arxiv.org/abs/2612.27461) about it |
| [@mrdoob](https://github.com/mrdoob) and the three.js authors | [three.js](https://github.com/mrdoob/three.js), which draws every part you turn on the screen |
| [Pixar Animation Studios](https://github.com/PixarAnimationStudios/OpenUSD) | OpenUSD, the suitcase a part travels to the iPhone in |
| Jean-Pierre Charras, who began [KiCad](https://www.kicad.org/about/kicad/) in 1992, its team and its [librarians](https://gitlab.com/kicad/libraries) | The checks on a circuit board, and the footprints and 3D models on Kettle's |
| The [NumPy](https://github.com/numpy) and [SciPy](https://github.com/scipy) communities | Arithmetic, a lot of it |
| Yonas Kolb ([@yonaskolb](https://github.com/yonaskolb)) | [XcodeGen](https://github.com/yonaskolb/XcodeGen), which sets up the project of the phone app |
| Simon Sapin ([@SimonSapin](https://github.com/SimonSapin)), [Kozea](https://github.com/Kozea) and [CourtBouillon](https://www.courtbouillon.org) | [cairocffi](https://github.com/Kozea/cairocffi), which drew the buttons inside Fusion |
| Wolf Vollprecht ([@wolfv](https://github.com/wolfv)) and the [mamba team](https://github.com/mamba-org) | micromamba, which fetches the engine without a fuss |
| Guido Dhondt ([@Dhondtguido](https://github.com/Dhondtguido)) and Klaus Wittig | [CalculiX](https://github.com/Dhondtguido/CalculiX), which solves the stress cases |
| [Bambu Lab](https://github.com/bambulab/BambuStudio), Prusa Research, Alessandro Ranellucci and the RepRap community | Bambu Studio, which slices the prints, and PrusaSlicer and Slic3r, which it grew out of |
| [Autodesk](https://www.autodesk.com) | Fusion, the CAD program next door |
| [Apple](https://developer.apple.com) | RealityKit, which stands the part in the room, and SwiftUI for everything round it |
| [NIST](https://trc.nist.gov/cryogenics/materials/materialproperties.htm) | The curves that say how much a metal shrinks in the cold |
| The [Blender](https://www.blender.org) community | Files for the viewer that's built into the iPhone, and the kitchen in the demonstration |
| The [Python](https://www.python.org) community | Most of RoeCAD is written in it |
| Alfredo Marco Pradil ([@marcologous](https://github.com/marcologous)) | [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk), the lettering in the pictures |
| The people behind the [Model Context Protocol](https://modelcontextprotocol.io) | The common language between the tool and your companion |

## Small print

Made by Triple Point. Not affiliated with, endorsed by or sponsored by the companies named here. The names and logos of the Roe tools and Triple Point belong to Triple Point.

Autodesk, the Autodesk logo and Autodesk Fusion are registered trademarks or trademarks of Autodesk, Inc., and/or its subsidiaries and/or affiliates in the USA and/or other countries. Apple, Apple Watch, iPhone, Mac, MacBook Pro and macOS are trademarks of Apple Inc., registered in the U.S. and other countries and regions. MATLAB and Simulink are registered trademarks of The MathWorks, Inc. See mathworks.com/trademarks for a list of additional trademarks. Claude is a trademark of Anthropic, PBC. Windows is a trademark of the Microsoft group of companies. All other names belong to their owners.

All rights reserved, see the [licence](LICENSE).
