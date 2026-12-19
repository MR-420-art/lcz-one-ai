# LCZ Director Studio

Upload a video, write your direction in plain words, and the studio edits it
right in your browser. Part of the LCZ ONE AI family.

**Live features**

- **AI Director** — upload a video (drag & drop), type a direction in English
  or Bangla ("make it 9:16 cinematic, add title Hello, speed fast"), preview
  on canvas, fine-tune manually, export a real video file (MP4 where the
  browser supports it, otherwise WebM). Understands trim, speed, filters,
  aspect size, title, caption, zoom, blur background, mute, volume, fade
  in/out, rotate and flip — and honestly lists anything it could not
  understand.
- **3D Studio** — browser 3D tilt/parallax/depth-zoom effects for a video or
  photo, with presets and video export. This is a browser effect, not a true
  3D render.
- **Code Lab** — HTML/CSS/JavaScript editor with live preview, examples and
  .html download.
- **Tools** — Thumbnail Maker, Subtitle (.srt) Maker, Image Filter,
  Text to Speech, Video Info.
- **👑 Crowns** — free credits: 100 to start, +50 daily claim, +100 account
  bonus. Exports cost crowns (video 10, 3D 15, thumbnail 2). Plans page is
  UI-only; payments are not live yet.
- **Account** — local sign up / log in / guest. Stored on the device only.
- **Settings** — accent color, export quality, crowns reset, clear data.
- Dark, professional theme with a sidebar menu. All UI text is English.

**Honest limits**

- Everything runs in the browser: videos never leave the device. Large
  videos can be slow, and export happens in real time.
- True AI video generation and real 3D rendering need a server; they are
  planned for a later version.
- Accounts and crowns live in `localStorage` on one device until a backend
  exists.

**Run it**

Open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

For GitHub Pages: push this folder to a repository and enable Pages on the
branch root. The site is a single static file with zero external requests
(no CDN, no web fonts), so it loads fast even on slow connections.

**About "hiding" the code**

`dist/index.html` is a minified build (smaller and harder to read). But be
honest with yourself: on public GitHub Pages the code **cannot be fully
hidden** — anyone can view the page source of a static site. Minification
only makes it less readable. Real code protection needs a server backend
that keeps the logic off the client.

## Update — Prompt Studio
- **Prompt Studio** (first menu item): write an idea or paste a script (English/Bangla), pick type (Ad/Story/Product/Education), length (15/30/60s), size (9:16/16:9/1:1) and theme, then **Generate Video** — script, scenes, headlines, captions, animated character and karaoke captions are created automatically. Scenes are editable, browser voice previews, recorded/uploaded voice + generated music go into the export (👑 10).
- **AI Improve** buttons in Prompt Studio and AI Director expand short ideas/directions.
- AI Director understands style presets: viral, professional, beautiful, clear, 3D look, add music.
- Honest limit: template intelligence in the browser; true AI video generation (cinematic 3D characters) needs a server/API later.
