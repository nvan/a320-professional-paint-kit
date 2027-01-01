# NVAN A320 Paint Kit

Paint your own livery for the A320ceo and the A320neo of NVAN A320 Professional. All you need is GIMP, Krita or Photoshop, or Blender to
[paint in 3D](#paint-in-3d).

![The numbered areas of the aircraft](aircraft.jpg)

1. **Open a template** from `templates`. The numbers are the same as in the picture.
2. **Paint** on the layer `PAINT HERE`. Add more layers next to it if you like.
3. **Hide the `GUIDES` group and export** as PNG with the template's name: `a320_tail.psd` becomes `a320_tail.png`.
4. **Put your PNGs in a new folder** with a file named `nvan-livery.json`:

   ```json
   {
     "name": "My Airline",
     "registration": "EC-ABC",
     "selcal": "AK-FP"
   }
   ```

5. **In Systems, open the Liveries tab** and import your folder, or a .zip of it. Done!

Paint only the files you want: the rest keeps the NVAN look. The engines have a file per type: `a320_engines_cfm` and
`a320_engines_iae` for the A320, `a320_engines_leap` (CFM LEAP) and `a320_engines_pw` (Pratt & Whitney)
for the A320neo. Your livery appears on the ones you paint.

We add the registration for you. If you painted it yourself, add `"registrationPaint": "painted"` to the file.

The A320neo has a **black window surround** around the cockpit, where the dashed violet line is in `a320_fuselage`. Your paint covers it. To keep it, show
the layer `BLACK WINDOW SURROUND` before you export, or tick it in Blender. The A320 never has it: make one livery for each.

The A320 flies with wingtip fences or with sharklets: paint both, they are in `a320_wings`, and your livery fits every A320. It is not offered on the A319 or the A321.

The red hazard marking on the engines now comes with the aircraft, and so do the oil and access doors of the engine cowls with their latches and texts. If you painted any of these, remove your own.

Started your livery with an older kit? It keeps working as it is. To paint the gear doors or the wingtip fences, copy your paint
into the new templates: everything is where it was.

No layers in your program? Paint on the pictures in `blank` instead. For a finished livery to look at or start from, open
`example`.

## Paint in 3D

Paint straight on the aircraft with [Blender](https://www.blender.org), which is free. Lines run on from one part to the next.

![The aircraft open in Blender](3d/blender.jpg)

1. **Open `3d/a320-paint.blend`** and press the **play button** at the bottom. The tab `NVAN Livery` opens.
2. **Paint** with the brush. Choose the engines and what the brush paints: the aircraft, its engines or the wingtip fences.
3. **Add your title or logo**: `Add a picture`, move it in front of the aircraft, `Stamp`. It can do both sides at once.
4. **Press `SAVE LIVERY`.** Your folder is ready in `3d`, with the livery's name.
5. **Import that folder** in Systems, in the Liveries tab. Done!

The gear doors have their own places, numbers 20, 23 and 24: what you paint there shows only on them.

Your paint is kept in `3d/layers`. Tested in Blender 5.2 LTS, 5.3 and 4.5 LTS; older ones cannot open the file.

**Another 3D program?** Use `3d/a320-paint.fbx`: one material per PNG, with the same name. In Substance 3D Painter, start from
the pictures in `blank`; the maps in `3d/mesh-maps` have the names it looks for. Put `3d/details` on top before you export; `a320_fuselage_surround.png` there is the black window surround, only if you want it.
We have not tested it there.

The 3D model is only for painting liveries for this aircraft: see [its license](3d/LICENSE.txt). Your liveries are yours.
