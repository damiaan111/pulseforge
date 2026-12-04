# Changelog

## 1.2.3-mac.1 (the `macos` branch)

- **Security:** `semver`, one of the pinned Python packages installed with lyrics, had a published advisory and is
  updated. **Settings → Setup & repair → Repair lyrics** brings an existing install up to date.
- The build tools' `cross-spawn` is updated for an advisory of its own; it is not part of the app.

## 1.2.2-mac.1 (the `macos` branch)

- **Security:** five of the pinned Python packages behind stems and lyrics had published advisories (aiohttp, certifi,
  filelock, nltk, setuptools). They are updated to fixed versions; nothing else in the locks moved. They run offline
  and only on your own files, so the exposure was small. **Settings → Setup & repair → Repair stems** (and lyrics)
  brings an existing install up to date.
- **Security:** Electron, the browser engine the app runs on, goes from 44.3.0 to 44.11.6, which closes four published
  advisories.
- The docs no longer describe the machine they were written on, there is a SECURITY.md, and the README starts with a
  quick start and what to do when something goes wrong.

## 1.2.1-mac.1 (the `macos` branch)

- **Exports are about half the size:** Balanced is the default quality (D53). Best is still in the export dialog and
  behind `--quality best`.
- The Mac build of 1.2.0: five atmospheres (Nebula, Aurora, Bokeh, Light rays, Silk), the Stage Lights and Aurora Night
  templates, a picture of every template in the Auto panel, songs read as intro, build, main and outro again, and the
  lyric and title fixes. See STATUS 4.96.

## 1.1.2-mac.1 (the `macos` branch)

- The Mac build of 1.1.2: the packaged app starts and exports outside the build machine, Check for updates (it opens the
  new disk image), and the WebGL context fix. See STATUS 4.94 and 4.95.

## 1.1.0

The first release with a Windows installer.

- **ISF shaders:** drop a `.fs` file in the modules folder, or add Vidvox's library as a component. Files
  that cannot run are listed with the reason.
- **Titles** can run vertically, grow a solid 3D side that follows the beat, and draw emoji in colour
  (with the Colour emoji component).
- **A real Windows app:** `Pulseforge-Setup-1.1.0.exe` installs Pulseforge with a Start menu and desktop shortcut, and
  `.pvproj` files open in it. Components live outside the program, in a folder you can choose, so updates leave them alone.
- **Remove optional models and libraries** from the app, and install them again whenever you like.
- **Auto:** colours from an image or the song's cover, the musical key, palette shifts at a chorus, Extract as template,
  and arrangement curves to keyframes.
- **MIDI files** drive parameters, note by note. **Combine audio files** into one track. **A video file** works as audio,
  and can stay as the background. **A/B render** puts two versions side by side. A read-only **node view** of the project.
- Thai breaks between words; the MilkDrop preset field is a searchable list; new visuals stay under the words.
- **File size** in the export dialog and `--quality`: Best, Balanced (about half on a busy picture) or Small (about a third).
- **After a crash, the studio comes back and offers your work.** Before, the autosave was on disk but the offer never appeared.
  A second crash within a minute asks what to do rather than leaving a blank window. Crash dumps stay on your disk.
- The preview comes back after a graphics driver reset.
- 23 MilkDrop presets with a shader that cannot run now fall back for that stage and say so. Auto no longer picks them.
- **Changed:** a Shadertoy effect that reads its input now sees the right colours, where the picture came out too dark. Projects
  with such an effect will look different.
- Auto remembers the picture its colours came from, ignores a key it is unsure of, and Lyric Focus and Cinematic Particles follow the
  key. Neon Grid and Cinematic Particles shift colour at the chorus.
- Uninstalling removes the `.pvproj` association. The Python sidecar gets three minutes to start.

## 1.0.0

The first version meant for other people.

- **MilkDrop:** about 1,750 community visuals through Butterchurn, as an optional download, rendering
  byte-identically from one run to the next.
- **The auto-director picks MilkDrop presets for the track.** Every preset was rendered and measured, so busy
  songs get busy pictures, and the ones that stay black or strobe are never chosen. Three new templates.
- **Exports work on any PC:** H.264 encodes on the CPU where NVENC is not available, at about half the
  speed and a slightly larger file for the same quality.
- **The generated presets are gone.** Save your own, or start from MilkDrop.
- **A launcher:** `Pulseforge.cmd` downloads what it needs, and you choose the components. MIT licence.
- Fixed: renders that stalled for two minutes at random, when two started as the app rebuilt its render page.
- **Rename a project** by clicking its name in the top bar.
- **New visuals stay under the words,** so turning one off and on again no longer hides the lyrics. The layer
  list gained **To bottom**.
- **With lyrics, Auto now reaches for MilkDrop Lyric:** the words sit on a plate and stay readable over any preset.
- Fixed: keys acting on the studio behind an open dialog; a MilkDrop click stacking a second layer; panels running
  off the left rail; render scratch folders piling up. A crashed window reloads and offers the autosave.
- Fixed: the beat grid drifting off the music over a song; long lyric lines cut off in Lyric Focus; a sung "I" or
  "a" costing its whole line the word timing.

Stems and lyrics need an NVIDIA card with driver 580 or newer. See `docs/STATUS.md` for what has and has not
been verified on real hardware.
