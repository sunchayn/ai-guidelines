---
name: capture-product-media
description: Use when capturing documentation screenshots, recording a demo GIF, or producing a product walkthrough video with voice over.
metadata:
  author: sunchayn
---

# Product Media

## Choose the path

| You need | Path |
| --- | --- |
| Still images for documentation or a README | Screenshots |
| A short silent loop, a recording, or a narrated walkthrough | Videos and walkthroughs |

Read "Rules for both paths", then follow only the path you need. "Before reporting"
applies to both.

## Rules for both paths

- Capture with a script kept in the repository, and update it when the UI changes.
- Prefer roles and test IDs as selectors.
- Capture against the running app with current source.
- Use demo data that looks real and shows the feature.
- Write to a temporary path first. Replace the real asset after checking it.
- Keep file names stable so links do not change.

## Path 1: Screenshots

### Script

- Use Playwright with a fixed viewport, such as 1440x900, and set `deviceScaleFactor: 2`
  on the context for sharp images.
- Write one function per feature, and let the script run only the chosen features.
- Isolate each shot, so one failure does not block the others.
- Start from a fresh context, and log in when the screen needs a user.
- Wait for the screen to be ready before the shot, such as the response having arrived.
- Crop with a clip rectangle in CSS pixels when only part of the screen matters.

### Steps

1. Pick the features whose UI changed.
2. Update the script for renamed controls, new steps and removed features.
3. Capture those features to the temporary path.
4. Open every image and look for clipping, closed menus, wrong tabs, errors and leftover
   data.
5. Replace the assets, and update the text that no longer matches an image.

## Path 2: Videos and walkthroughs

| Output | Record with | Edit with |
| --- | --- | --- |
| Short silent loop or GIF | Playwright `recordVideo` | `ffmpeg` |
| 4K clip | `chrome-capture` | `ffmpeg` |
| Narrated walkthrough, captions, highlights or several scenes | `chrome-capture` | Remotion |

### Plan

1. Write the storyline as a short list of beats, and the voice over script when there is
   narration. Get it approved before recording.
2. Say what the product is in the first sentence, and remove fluff from every line.
3. Make it one continuous walkthrough, like a tutorial, with no idle pauses between
   scenes.

### Record

- Drive the app with a script, with one function per scene.
- A headless recording shows no pointer, so add a cursor element to the page. Move it at a
  natural speed, and show each click.
- Finish the page setup before recording starts, so nothing has to be trimmed.
- With narration, generate the audio first and let the length of each voice line set the
  length of its beat. Never announce a result before it appears.
- Write the times of voice lines and the position of highlighted elements to a JSON file,
  so the edit does not rely on guessed numbers.

Starting values for pacing are below. Adjust them after watching a draft.

| Moment | Seconds |
| --- | --- |
| Pointer move | 0.4 |
| Pause before a click | 0.15 |
| Pause after a click | 0.6 |
| Pause after a menu opens | 1.2 |
| Pause on a result | 1.5 |

### Record in 4K

Record a 1280x720 layout at a device scale factor of 3. The UI text stays readable and the
video is a real 3840x2160, not an upscale.

Playwright's `recordVideo` is not enough, and the `deviceScaleFactor` option of the
context does not raise the video resolution. Use the `chrome-capture` package from
<https://github.com/paulirish/chrome-capture> for every 4K recording. It records through
Chrome's `Page.startScreenRecording` and needs Chrome 153 or newer. Read its README for
the current options, and ask before adding it.

```js
import { chromium } from '@playwright/test';
import { startRecording } from 'chrome-capture';

const browser = await chromium.launch({
    channel: 'chromium',
    headless: true,
    args: ['--force-device-scale-factor=3'],
});
const context = await browser.newContext({ viewport: { width: 1280, height: 720 } });
const page = await context.newPage();

await page.goto(url);
await page.waitForLoadState('networkidle');

const recording = await startRecording(page, {
    outputPath: 'raw.mp4',
    frameRate: 30,
    maxWidth: 3840,
    maxHeight: 2160,
});

await play(page);
await recording.stop();
await browser.close();
```

The raw file is AV1. Convert it to constant 30 fps H.264 with a keyframe every second, so
that editing tools can seek it.

```bash
ffmpeg -i raw.mp4 -vf "fps=30,scale=3840:2160:flags=lanczos,format=yuv420p" \
    -c:v libx264 -crf 17 -preset medium -g 30 -keyint_min 30 -movflags +faststart clip.mp4
```

Check the size and codec with `ffprobe` before using a clip. 4K clips are large, so check
the free disk space.

### Edit with Remotion

Use Remotion for anything that needs narration, captions, highlights, zooms, title scenes
or several clips joined together. Apply the `remotion-best-practices` skill from
`remotion-dev/skills` for the current APIs. If it is not available, stop and suggest
installing it. Ask before adding Remotion to a project, and check that its license covers
the user.

Project layout:

- Keep the Remotion project and the recording scripts together, with clips and audio under
  `public/`. Load them with `staticFile()`.
- Compose at 1920x1080 and 30 fps.
- Build the timeline from the JSON files that the recording and audio steps write. Compute
  the duration with `calculateMetadata`.
- Register one composition for the full video, and one per scene for quick checks.
- Give each scene its own `Sequence`.
- Keep colors and fonts in one theme file that follows the product. Load fonts before
  measuring text.

Editing:

- Animate with `useCurrentFrame()` and `interpolate()`. CSS transitions and animations do
  not render.
- Draw highlights and captions in Remotion, never in the recorded page. Positions measured
  in CSS pixels are multiplied by 1.5 in a 1920x1080 composition.
- Keep highlights subtle and in the product's style, and remove them when their target
  closes.
- When one clip continues across two scenes, do not add a tail or a fade between them,
  because the picture freezes or jumps.
- End a clip shortly after its last voice line or highlight, so there is no idle time.

Check and render:

1. Preview in Remotion Studio with `npx remotion studio`.
2. Render stills at each voice line and highlight with `npx remotion still`, and open
   them.
3. Render short ranges at a low scale to check transitions, using `--scale=0.25` and
   `--frames`.
4. Render the final file. A 1920x1080 composition becomes 4K with `--scale=2 --crf=16`.

```bash
npx remotion render <composition-id> out/walkthrough-4k.mp4 --scale=2 --crf=16
```

### Short loops and GIFs

- Keep the story short and linear, around 10 to 15 seconds.
- Cut the page load from the start with `ffmpeg`.
- Set a size limit before converting. Lower the frame rate or shorten pauses to meet it.

### Check the video

- Extract frames into a contact sheet and look for clipping, wrong states and errors.
- Check that the narration matches the screen, and that no pause feels idle.
- Check pronunciation, audio joins and unfinished sentences.

## Before reporting

Confirm the new file was created and differs from the previous one. Check the cost before
generating paid audio or video.
