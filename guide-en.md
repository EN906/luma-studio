# Frame 930: Photo Studio user guide

[Open Frame 930](https://luma-en906.idealhymn4096.chatgpt.site/?lang=en) · [Project home](README.md) · [繁體中文](guide-zh-TW.md)

Start with a single photo or jump straight to a tool. On a narrow screen, swipe the bottom toolbar sideways to reach all 12 tabs.

[Quick start](#quick-start) · [Preview](#preview-and-compare) · [Color](#color-and-style) · [Zoom](#digital-zoom-repair) · [Starburst](#starburst) · [Water](#water-and-reflections) · [Glass](#glass-and-white-balance) · [Blur](#blur-and-focus) · [Frames](#frames-text-and-watermarks) · [Batch editing](#recipes-and-batch-editing) · [Export](#full-resolution-export) · [Offline](#offline-use-and-updates) · [Troubleshooting](#troubleshooting) · [Privacy](#privacy-and-credits)

## Quick start

1. Open [Frame 930: Photo Studio in English](https://luma-en906.idealhymn4096.chatgpt.site/?lang=en) in Safari on your iPhone. To launch it from your Home Screen, tap **Share**, choose **Add to Home Screen**, then tap **Add**. If Safari offers **Open as Web App**, leave it on.
2. Try a look on the sample coastal train. The image is generated and the camera settings are examples. Tap **Import photos** to edit and save your own pictures. Start with originals from your photo library when possible.
3. Use **Fix** for color casts or soft details. Choose a base in **Style**, try a look in **Filters**, then fine-tune the light in **Adjust**. Skip any step you don’t need. New photos start without a frame.
4. Check the pixel dimensions and format in **Export**. Tap **Export photo**, then **Save to Photos** and **Save Image** in the share sheet.

**Language and appearance**　Tap the gear to open **Studio settings**. Dark, Light and System take effect immediately. Choose English or 繁體中文 under **Language at next launch**. Save your edits before reopening. To read this guide in Chinese, jump to [繁體中文](guide-zh-TW.md).

## Preview and compare

- **Check a change.** Press and hold the original-view button to see the untouched image. Release to return to your edit. Tap **Compare** and drag the divider across a detail. In **Fix**, use **Hold for before** to compare the repair while keeping your other color and layout choices.
- **Inspect a detail.** Pinch, double-tap or use the zoom controls to enlarge the preview up to 8×. Drag with one finger to pan, or two while painting. Preview magnification has no effect on export size.
- **Read the histogram.** The left and right percentages show how many preview pixels reach the dark or bright limit in at least one color channel. If clouds look flat white, lower the highlights and see whether any texture returns. The histogram uses a smaller preview, so the numbers are approximate.

## Color and style

**Style** offers 14 styles plus **As shot**. Skin undertones mainly affect complexion. Mood styles affect the whole scene. For a portrait, try **Honey** and check whether cheeks or white clothes look too warm. Style is applied before the filter and manual adjustments.

**Filters** offers 26 looks plus **Original**, grouped under Picks, Classic, Camera, Film and CCD. Strength controls the look’s color and effects, including grain, glow and vignetting. **Adapt to scene** responds to light and color. It starts at 65% for most looks and 25% for Classic. Set it to 0% for a fixed treatment across a series. Switching back to Original keeps your style and manual edits.

**Adjust** controls exposure, contrast, saturation and temperature. Use **Color grading** to tint shadows, midtones and highlights separately. In **Sky and land**, hold the sky preview button to check rooflines and ridges before editing the sky and ground independently. Texture controls and the date stamp are here too.

| Scene | Starting point | What to check |
| --- | --- | --- |
| Sunset on the coast | Try Afterglow, then lower sky exposure slightly | Gradations around the sun and detail along the shore |
| Overcast street | Try Mist for soft color or Ink for monochrome | Separation between gray walls and sky |
| Indoor portrait | Pair a skin undertone with a subtle Portrait Print filter | Cheeks, lips and white clothing |
| Neon at night | Start with Night Halation and little extra grain | Small lettering around glowing signs |

The same platform in the afternoon, with the original on the left. On the right the sky is slightly darker, which brings out the pink and orange near the horizon.

<table>
<tr><th width="50%">Original</th><th width="50%">Finished</th></tr>
<tr><td width="50%" align="center"><img src="images/platform-before.jpg" width="320" alt="Platform in the afternoon before editing"></td><td width="50%" align="center"><img src="images/platform-after.jpg" width="320" alt="Platform in the afternoon after editing, with a darker sky and a pink horizon"></td></tr>
</table>

These looks approximate camera and film characteristics. Lighting, in-camera noise reduction and sharpening all affect the result.

## Digital zoom repair

Open **Fix** and find **Digital zoom repair**. Choose a mode, select **Tap a subject to see it at full size**, then tap the area you want to inspect. Drag the divider across the detail. This close-up isolates the zoom repair. Check color and framing in the main preview.

| Mode | Best for | What to try |
| --- | --- | --- |
| Faithful | Buildings, daylight scenes and distinct outlines | Uses no AI. Start with light noise reduction and inspect straight edges |
| Text | Signs, labels and documents | Uses no AI. Adjust **Protect strokes** until adjacent strokes stay separate |
| Natural | Travel photos and handheld distant subjects | Varies the amount of AI processing according to lens information and blur |
| Extreme zoom | Distant scenes with very soft detail | Check railings, leaves and tiles for repeated patterns. Switch back to Natural if texture looks artificial |

**Repair scale** describes the scale of blur being treated. For a photo shot at 10× or 25×, start with the scale Frame 930 suggests. For colored speckles in shadows, start with **Color noise**. You can limit AI processing to the subject. **Check names, street numbers and other critical text against the original.** If a stroke has disappeared, the model may guess it incorrectly.

## Starburst

**Starburst** sits between **Style** and **Water**. It adds rays to streetlights, headlights and other bright points. Choose a ray count to turn it on, and Frame 930 looks for lights automatically.

| Option | What it does | Default |
| --- | --- | --- |
| Auto-detect lights | Finds small, isolated round lights against darker surroundings and skips rectangular windows | On |
| Sensitivity | Higher values find more lights, with more wrong picks | 42% |
| Pick lights | Tap the photo to add or remove a star, up to 32 by hand | None |
| Individual light colors | Choose a color, tap **Recolor light**, then tap a light that already has a star | Automatic |
| Rays | 4, 6, 8, 10 or 12 | 8 |
| Intensity, Length | Brightness and reach of the rays | 70%, 51% |
| Rotation | −45° to 45° | 0° |

**A light you want has no star.** Auto-detection can miss large bulbs, or streetlights next to railings and leaves. Tap **Pick lights**, then tap the light. To keep only your own picks, turn off **Auto-detect lights**.

**A window has a star.** A distant window only a few pixels wide can pass for a light. Tap **Pick lights**, then tap the star to remove it.

## Water and reflections

Open [Water](https://luma-en906.idealhymn4096.chatgpt.site/?lang=en&tab=water) between **Starburst** and **Fix**. Choose an area, then an effect. A turquoise overlay shows the selection during editing and disappears when you finish.

- **Shore** works well for a level shoreline. Select an effect, then tap the waterline. The effect applies below it. Paint to add areas or erase to protect a boat or pier. Moving the line keeps your marks.
- **Local** suits winding rivers and puddles. Trace an area with **Lasso** and release to fill it, or use **Paint** for small details. An empty selection changes no pixels. Use **Undo stroke** for the last mark or **Clear marks** to start over on this layer.
- **Full** applies the effect across the image. Erase areas you want to protect. A synthetic reflection still appears only below its axis.

**Water** reduces glare while preserving ripples. **Mirror** smooths waves horizontally. **Reflection** creates a synthetic reflection from the scene above the axis. In Local mode the axis starts at the top of the selection. Use **Set axis** to place it yourself. Expand **Feather, glare and waves** to refine the edge, glare, smoothing and waves.

In the photo below, **Reflection** replaced the lower part of the frame with a synthetic reflection. There is no water in the original.

<table>
<tr><th width="50%">Original</th><th width="50%">With reflection</th></tr>
<tr><td width="50%" align="center"><img src="images/tracks-before.jpg" width="320" alt="Tracks in fog before editing, with a platform railing at the bottom"></td><td width="50%" align="center"><img src="images/tracks-after.jpg" width="320" alt="Tracks in fog after editing, with a synthetic reflection at the bottom"></td></tr>
</table>

**Example · Smooth the middle of a lake while keeping a boat sharp**

1. On the first layer choose **Shore** and **Water**. Tap the shoreline and finish. Use **Erase** over the boat and pier.
2. Tap **+ Layer**. On the new layer choose **Local** and **Mirror**. Use **Lasso** to outline the middle of the lake, avoiding the boat.
3. Reduce **Layer mix** and increase **Feather** gradually. Toggle **Hide** and **Show** to compare the waves and edges.
4. To add a reflection, use another local layer. Set the axis where the buildings meet the shoreline.

Each photo supports up to four layers, applied in order. Selecting a layer does not reorder it. No setting can recover detail lost to completely blown highlights.

**Comparisons and resets**　Use **Hold before water edits** to hide all water layers temporarily, keeping color and repairs in view. **Reset layer** clears the selected layer. Resetting repairs leaves water layers in place. Resetting the entire photo in **Export** also clears the water edits.

## Glass and white balance

For waves or reflections on a lake, use **Water**. For a person or a cabin light reflected in a window, open **Fix**.

For a photo taken through a window, start in **Fix** with **Auto remove** under glass reflections. Raise the amount gradually and watch the lights outside the window. If an indoor reflection remains, use **Paint out** on the remaining patch and apply the fill. The fill estimates missing content from nearby pixels. Avoid faces and important text.

For a blue or yellow cast, try automatic white balance or sample a white or gray object that still has visible texture. For a portrait under neon lights, sample skin and limit the correction to the affected area to retain the colors in the background.

**Haze and tone**　Start with automatic repair. Increase dehaze gradually if distant hills look washed out. Lower highlights to protect clouds and lift shadows to open dark areas, then adjust clarity for edges. The before button in **Fix** keeps water effects visible.

## Blur and focus

In 1.4.2, the editor protects shadows after applying repairs and blur. Check fine hair and dark clothing at high magnification. If you see sharp black fragments in the background, check your version in Studio settings and follow [the update steps](#offline-use-and-updates).

Open **Blur** and tap the subject you want to keep sharp. The simulated aperture ranges from f/0.95 to f/16. Smaller numbers generally give a softer background. Try f/4 first. If ears, hair or glasses go soft, widen **Sharp range**, then use the brush to restore missed edges. You can also adjust foreground blur and the shape of out-of-focus highlights.

## Frames, text and watermarks

- **Photo** shows the camera, lens, focal length, aperture, shutter speed, ISO and date when available. If a messaging app removed the metadata, import the original or fill in only the fields you know.
- **Frame** offers six layouts. Turn it on and choose Blurred backdrop, Info bar, Film, CCD, Instant paper or Simple border. Turn it off to keep the photo borderless.
- **Text** lets you combine camera settings with your own captions. Info bar, Film and CCD use fixed arrangements. Try Instant paper or Simple border for more control over placement.
- **Mark** adds text, camera settings or a graphic even without a frame. Check the corners at full size so a mark or date does not cover your subject.

<table>
<tr><th width="50%">Blurred backdrop</th><th width="50%">CCD</th></tr>
<tr><td width="50%" align="center"><img src="images/fireworks-after.jpg" width="430" alt="Fireworks in the blurred backdrop frame, with the phone model and exposure below"></td><td width="50%" align="center"><img src="images/night-lights-after.jpg" width="430" alt="A night scene in the CCD frame, with shooting mode, battery, exposure and date in the corners"></td></tr>
</table>

## Recipes and batch editing

Tap the bookmark, give your recipe a name and save it. You can keep up to 24 recipes on this device. Tap a recipe name to apply it to another photo. Recipes include the filter, adjustments, style and starburst settings. They leave out photos, text, masks, hand-picked lights and individual light colors.

**Move recipes to another device or address.** In **My recipes**, tap **Export all** and keep the JSON file. In the new place, open **My recipes**, tap **Import recipes** and choose the file. Duplicates are skipped. The web edition and the Android app use the same format. Android saves the file in Download/Frame 930.

Add up to 30 photos and tap thumbnails to switch between them. Each keeps its edits during the session. In **Photo**, use the multi-photo option to copy the current adjustments to the other images. Water selections and glass fills stay with their own photos. Review each image after copying. For color alone, use a recipe.

Tap ↺ beside a changed control to restore just that setting. A section reset applies to that group. The bottom of **Export** lets you reset the entire photo. Where an **Undo** message appears, tap it promptly to reverse the action.

## Full resolution export

Use **Export** to set the file options, then tap **Export photo** or **Export all** at the top. Each new session starts at full size. Frame 930 renders from the original file, keeping the small preview separate.

| Option | Result |
| --- | --- |
| Long edge set to **Full** | An 8064 × 6048 original stays at those dimensions without a frame. A frame adds pixels around the original image |
| 2048, 3072 or 4096 | Sets the long edge of the whole output, including the frame. Smaller unframed images stay at their original size |
| JPG | Defaults to quality 100. Compression is still lossy. Convenient for photo libraries and sharing |
| PNG | Stores the edited pixels losslessly. Typically larger, useful if you plan to edit again |
| Color and metadata | Choose Auto, Display P3 or sRGB on supported devices. Review shooting details and location separately |

After selecting a smaller size, tap **Restore full size and quality** to return to the original dimensions. Check the dimensions before export, then verify the actual size, format and file size below the result. If a device cannot handle the requested size, remove the frame, process one photo at a time or choose a shorter long edge. Frame 930 does not silently reduce resolution to finish the export.

**HDR and pixel dimensions are separate.** After color edits, repairs, a watermark or a CCD frame, Frame 930 skips the original JPG HDR gain map by default. Forcing it back on can give unexpected brightness. Keeping the pixel dimensions does not guarantee the original bit depth, HDR or every metadata field.

On iPhone, tap **Save to Photos** and choose **Save Image**. For multiple results use **Save all**. If file sharing is unavailable, use **Download** or **Download all**. **Check that the files are in Photos or Files before closing the page.**

## Offline use and updates

**Android app**　Requires Android 10 or later. To keep your settings and recipes, install the update over Luma Studio 1.4.1. Previous exports stay in the Luma folder. Builds are posted in [Releases](https://github.com/EN906/frame-930-photo-studio/releases). Download the APK, open it and follow the prompts to allow the install. Keep Android System WebView updated.

Import photos with the system picker. Choose a format and export one photo or the batch. Tap **Save to gallery** or **Save all**, wait for confirmation and look in Pictures/Frame 930. Models are bundled and the app asks for no network permission. The network setup below applies to the web edition.

**Web edition**　Open Frame 930 while connected and look in Studio settings for **Essential tools are available offline**. If you launch from the Home Screen, check there too. Save Depth, Reflection and Inpainting individually or choose **Save models offline** for all three, about 65 MB in total. Wait until each row says **Saved**.

AI zoom, depth and glass models need WebGL 2. The browser can clear cached files when space is low. Removing models leaves photos and recipes alone. To pick up an update, save your work, open Frame 930 online, close all Frame 930 tabs and Home Screen windows, then reopen it.

## Troubleshooting

- **Water still under Fix?** Save your work, then reopen Frame 930 online. Swipe the bottom toolbar to find Water beside Starburst. Check for version 1.2.0 or later at the bottom of Studio settings.

- **No export button?** The sample is for trying effects. Import your own picture to see **Export photo**.
- **A result looks soft?** Compare the saved dimensions with the export settings. If they match, turn off smoothing, glow, blur and noise reduction one at a time. If only a shared copy looks soft, check the file from before it was sent.
- **No local reflection?** Check that the right layer is visible, its mix is above zero and part of the selection lies below the reflection axis.
- **Import or AI unavailable?** Image support depends on browser decoding. Try JPG or PNG. Download models while online, or use Faithful or Text for zoom repair without AI.
- **Missing recipes?** Recipes stay in the browser or app where you saved them. They do not sync on their own. Export them from the old device and import them on the new one. See [Recipes and batch editing](#recipes-and-batch-editing).

## Privacy and credits

The editor processes photos on your device. Loading the site, fonts and models makes ordinary network requests. The browser can retain preferences, recipes, logos and watermarks. It does not automatically save an editable project with your photos and brush strokes. Clearing site data removes local settings.

Before posting, review **Write location** in **Export** and look for visible place names or dates. Hiding frame text does not strip location metadata.

EN906 maintains Frame 930: Photo Studio, which builds on Photo Retune’s image processing. Components include exifr for camera metadata, Real-ESRGAN for zoom detail, Depth Anything V2 Small for depth estimation, LaMa for local fills and reflection-removal (includes DINOv3) for glass. Components, models and fonts keep their respective licenses.

[Privacy](https://luma-en906.idealhymn4096.chatgpt.site/privacy.html#english) · [Components and licenses](https://luma-en906.idealhymn4096.chatgpt.site/licenses.html) · [Report an issue](https://github.com/EN906/frame-930-photo-studio/issues)

When reporting a problem, include your device, system version, original dimensions, steps and export settings. Keep personal information, addresses and location metadata out of public reports.
