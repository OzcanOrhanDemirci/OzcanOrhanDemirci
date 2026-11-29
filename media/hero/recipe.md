# Hero: Fener, a seamless 7 s loop

Chosen by Özcan on 2026-11-22 from three loops (Fener, Ayna, Ada), with no text over it. Redrawn on 2026-11-29 from the revised scene (pc_graphics `81342d1`): a baked two-shot scene, an FFT sea, real firs as dark silhouettes, a lantern that no longer stripes its beam. Rendered headless in [pc_graphics](https://github.com/OzcanOrhanDemirci/pc_graphics), scene `fener`, shot A as Özcan framed it (the fir we stand beside on the right, branch tips on the left, the island's low shore): one half turn of the lamp at the scene's own speed (lamp.period 14 s, so the picture repeats every 7 s), the waves rounded to whole periods of 7 s so the sea closes too. The revised scene bakes each shot once at load and draws every frame with the same fixed samples, so there is no `--frames` averaging any more. Then `python tools/hero.py` crops to 2:1, takes every second frame (15 fps) and writes the WebP.

```
cd C:/dev/pc_graphics
cmd /c C:\dev\pc_graphics\build.bat
./build/pc_graphics.exe --scene fener --headless --loop 210 --seconds 7 --width 1920 --height 1080 --view A --out C:/Temp/pcg/fener2/cap/hero
# seam check: the frame at t = T must equal frame 0
./build/pc_graphics.exe --scene fener --headless --loop 1 --seconds 7 --time 7 --width 1920 --height 1080 --view A --out C:/Temp/pcg/fener2/cap/hero_seam
```

If the frames are rendered elsewhere, point `frames` in `recipe.json` at them. The seam check: the frame at t = 7 s must equal frame 0 (2026-11-29: mean difference 0.0, max 1 level).
