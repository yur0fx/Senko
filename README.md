# Senko

**Senko** (閃光, "flash") is a free After Effects panel made for anime and AMV editors.
Works in After Effects 2020 to 2026, on Windows and Mac, on any hardware: a gaming
graphics card, integrated graphics, or just the processor.

## Download

👉 **[Get the latest version](https://github.com/yur0fx/senko/releases/latest)**

- **Windows:** download `Senko-Setup-x.x.x-exe.zip`, unzip it, close After Effects and run
  `Senko-Setup-x.x.x.exe`. If Windows shows "Windows protected your PC", click
  **More info → Run anyway**.
- **Mac:** download `Senko_vx.x.x.zip`, unzip it, close After Effects, then right-click
  `Install-Mac.command` → **Open**.

Then start After Effects and open **Window → Extensions → Senko**.

Senko updates itself: when a new version is out, the panel offers it with one click.

## What's in it

- **Upscale & interpolate**: one card to upscale (Real-CUGAN / Real-ESRGAN) and add in-between
  frames (RIFE, or **GMFSS Anime** for much less warping on big moves). Interpolation keeps the
  clip length and skips held frames. Options live in their own **Settings** window.
- **Content fill**: remove things from video, like Content-Aware Fill but faster: the real background comes from
  other frames, and AI fills only what no frame shows, without flicker. Own panel: **Senko Content Fill**.
- **Object mask**: click or paint (like Roto Brush) on a character to mask it through the whole clip, in its own floating
  window. Green dots add, red dots cut out gaps (between arms, legs, hair). Pick **Fast**,
  **Standard** or **Best** model, and **AI fine** edges for hair and fur.
- **Duplicate Frame Remover**: finds and removes repeated frames in anime footage
- **Scene cut finder / Sequence**: finds every cut in a clip and splits it into layers
- **Graph**: a value graph for easing keyframes, with an eyedropper and custom handles
- **Presets**: quick-apply effects, presets and curves (double-click to apply), FX Console style
- **Layers**: Precomp each, Decomp, Duplicate, Rename, Sequence and Invert
- **Copy style**: copy effects (keyframes, easing, expressions) from one layer and paste them onto others,
  as they are or fitted to each layer's length
- **Senko Bar**: your own buttons for menu commands, scripts, effects and code
- **Device choice**: every AI tool can run on Auto, your dedicated card, integrated graphics or
  the processor, so it works on low-end PCs too
- **Look**: Glass or Flat theme, with optional glow

AI models download the first time you use them, so the installer stays small.

## What's new

- **4.63.5**: Upscale / Object mask no longer stop with 'couldn't save the frame: Object is invalid' after a Ctrl+Z.
- **4.63.4**: Graph Elastic/Bounce on Time Remap no longer fails with 'Value out of range'.
- **4.63.3**: Opening another Senko panel no longer stops a running scan, Upscale, Object mask or Content fill.
- **4.63.2**: A full disk says 'your disk is full' instead of ENOSPC.
- **4.63.1**: Duplicate Frame Remover Finish no longer fails with 'Value -0 out of range'.
- **4.63.0**: PC speed test. Senko times your PC once, then every Auto setting fits your hardware (Customize > Performance > Test this PC).
- **4.62.7**: Graph Apply says why it can't find the keyframes; skipped-layer tips are no longer sent as error reports.
- **4.62.6**: Decomp works again in After Effects 24+ (no more 'Nothing came out, so the precomp stayed').
- **4.62.5**: a remover tip no longer sent as an error report.
- **4.62.4**: more detailed automatic error reports.
- **4.62.3**: clearer message when a layer was deleted; error logs name the failing command.
- **4.62.2**: Upscale / Interpolate work on parented clips again.
- **4.62.1**: Decomp fixed on AE 2021 and never deletes a precomp when nothing comes back.
- **4.62.0**: The update notice shows as soon as After Effects opens, even if the Senko panel is closed, with Update now right in it.
- **4.61.6**: Brave panel: minimize no longer gets it stuck, and resizing the panel is easier.
- **4.61.5**: Watch opens faster: Brave panel ready at once, Brave comes up when your mouse reaches the panel.
- **4.61.4**: Tips like 'no effects to copy' are no longer sent as error reports.
- **4.61.3**: Paste image no longer fails when another app is busy with the clipboard.
- **4.61.2**: Revert on a Sequence says how to undo it.
- **4.61.1**: A missing custom background is a tip now, not an error report.
- **4.61.0**: Feedback and error reports also reach Senko's maker as private GitHub issues, so problems get fixed faster.
- **4.60.3**: Revert works again after Upscale, Frame interpolation and the Duplicate Frame Remover.
- **4.60.2**: Brave panel fix: no more "Couldn't find the Senko panel on screen" after closing and reopening the panel.
- **4.60.1**: Watch: YouTube, TikTok, Instagram and the web inside After Effects (Tools > Watch). On Windows a real Brave window sits inside a Senko panel (your logins, Brave Shields), docks and resizes with it; no Brave: AE's built-in browser.
- **4.58.0**: Paste image: put a copied picture (screenshot, browser image, copied image/video files) into the comp at the playhead. PSTE button in Tools > Create, or Ctrl+V in the panel.
- **4.57.3**: Content fill: big holes no longer refused with "The hole covers most of the picture", and a mask the wrong way round is flipped by Senko itself.
- **4.57.2**: After Effects 2021 fixes: Render Queue "Property is read-only" error, and "didn't save frame" when saving frames one at a time.
- **4.57.1**: Graph keyframes mode fixes: CPY copies the curve again, and Apply works after adding a layer.
- **4.57.0**: PlayStation and Xbox looks (Customize > Look), each with its own theme; Glass and Flat unchanged.
- **4.56.4**: fixes "The fill/matte frames weren't found" on After Effects 2021.
- **4.56.3**: fixes "The fill frames weren't found" in Content fill for names with [ ] in them.
- **4.56.2**: fixes "The matte frames weren't found" on Object mask Apply for layers with [ ] in their name.
- **4.56.1**: Object mask rebuilt on [Sammie-Roto 2](https://github.com/Zarxrax/Sammie-Roto-2) (SAM 2.1 tracking +
  MatAnyone 2 matting for hair and soft edges), set up by Senko itself; learns from your applied masks.
- **4.55.2**: fixes "didn't save frame 1" in After Effects 2020/2021, and adding layers past 3 hours.
- **4.55.1**: Graph fits the curve on lots of keyframes and zooms in on a segment.
- **4.55.0**: Layers section (Precomp each, Decomp, Duplicate, Rename, Sequence, Invert) and Copy style
  (Copy fx / Paste fx / Paste fitted).
- **4.54.5**: Graph no longer errors on the Curves effect's curve.
- **4.54.4**: Object mask and Content fill work on the whole clip when the work area misses it.
- **4.54.3**: Content fill no longer tears the background on still shots.
- **4.54.2**: Content fill no longer leaves an outline round glowing characters.
- **4.54.1**: Content fill no longer leaves a thin outline round the fill.
- **4.54.0**: Object mask brush like Roto Brush, unlimited strokes, AI fine edges.
- **4.53.0**: new **Content fill** tool.
- **4.52.4**: curves now work on Mask Path and shape Path keyframes.
- **4.52.3**: GMFSS Anime is offered only with a dedicated graphics card, and always runs on it.
- **4.52.2**: GMFSS Anime runs fully on the graphics card, with a faster motion search and less memory.
- **4.52.1**: GMFSS Anime interpolation model.
- **4.52.0**: compact Upscale & interpolate card, Settings window, Less warp option.
- **4.51**: Interpolate skips held frames; fix for "Couldn't write the matte".
- **4.50**: new Glass look, eyedropper picks from the comp, Object mask reaches the frame edges.
- **4.49**: Object mask in its own window; fixed update check.
- **4.47 – 4.48**: much faster interpolation.
- **4.44 – 4.46**: automatic error reports, smoother mask preview, red dots cut out small gaps.
- **4.37 – 4.43**: device choice per tool, interpolation keeps clip length, no more grey or
  see-through clips, native timeline label colours, Sequence trims each cut.
- **4.34 – 4.36**: Upscaler works without a Vulkan card, one Upscale & interpolate card,
  double-click presets, Fast / Standard / Best mask models.

## Feedback

Found a bug or have an idea? Use the **speech-bubble button** at the top of the panel
to send it straight to me.

Made by **yur0fx** · [TikTok](https://www.tiktok.com/@yur0fx)
