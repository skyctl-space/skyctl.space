# skyctl.space

The home page of [skyctl.space](https://skyctl.space): open-source astronomy apps and code. Plain HTML and CSS, without a build step. GitHub Pages serves what is on `main`.

| Address | What is there |
|---|---|
| `/` | The apps and their parts |
| `/sunlapse/` | [SunLapse](https://github.com/skyctl-space/sunlapse) |
| `/sunlapse/manual/` | The manual of the newest SunLapse, and one folder for each version |
| `/imager/` | [SkyCtl Imager](https://github.com/skyctl-space/skyctl-imager) |
| `/skyctl/` | Goes on to [skyctl.app](https://skyctl.app/) |
| `/skyview/` | Goes on to the [live map](https://skyctl.app/skyview/) |

To see a change before it is live, serve the folder: `python3 -m http.server`, then open http://localhost:8000.

## The manual

Everything in `sunlapse/manual/` except `manual.css` is generated from `docs/` of SunLapse, so change the text there. For a new version, in the folder of SunLapse:

```bash
scripts/manual.py 1.0.0-beta.15 /path/to/skyctl.space
```

It writes the newest manual and a copy for that version, and leaves the copies of older versions as they are.

## The timelapse

`video/day-960.mp4` and `day-640.mp4` are a day of 23 December 2026, made and exported with SunLapse. The timeline on the page is that day's own data: `day` in `sunlapse/index.html` has the time and the sharpness of every stack.

For another day, make the two sizes with a key frame every 8 frames, so that dragging through the day stays smooth:

```bash
ffmpeg -i export.mp4 -vf scale=960:-2 -c:v libx264 -preset slow -crf 30 -g 8 -bf 0 -pix_fmt yuv420p -movflags +faststart -an video/day-960.mp4
```

## Licence

The pages are under the [MIT licence](LICENSE). The timelapse and the other pictures of the Sun belong to their author. The picture of the map has star data from ESA (CC BY-NC 3.0 IGO) and the DSS2 color sky photograph (Digitized Sky Survey, STScI/NASA, colored and healpixed by CDS), for non-commercial use. The fonts are under the [SIL Open Font Licence](fonts/OFL.txt).
