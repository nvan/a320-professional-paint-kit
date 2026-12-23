# NVAN A320 Paint Kit

Paint your own livery for the NVAN A320 Professional. All you need is GIMP, Krita or Photoshop.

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
`a320_engines_iae` for the A320, `a320_engines_leap` for the A320neo. Your livery appears on the ones you paint.

We add the registration for you. If you painted it yourself, add `"registrationPaint": "painted"` to the file.

No layers in your program? Paint on the pictures in `blank` instead. For a finished livery to look at or start from, open
`example`.
