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

## Update — LCZ ONE AI: Chat + Flow Studio (unified app)
- Renamed to **LCZ ONE AI** (subtitle: Chat + Flow Studio). Own brand only — no Muse/Google Flow names or logos.
- **💬 Chat Director** (first page): say it in one line, Bangla or English ("আমার আইডি কার্ড সার্ভিসের ৩০ সেকেন্ডের 3D বিজ্ঞাপন বানা"). It builds the full project — script, character sheet, cinematic English scene prompts, voice lines, captions — and follow-ups ("আরও সুন্দর কর", "9:16 কর", "ভয়েস যোগ কর", "শেষে যোগাযোগ দাও") update the project in chat.
- **🎬 Flow Studio**: scene board with one consistent character in every prompt, editable headline/dialogue/visual prompt/camera/duration, per-scene prompt copy + "Copy all prompts", clip upload per scene (animated placeholder otherwise), preview with captions, final export with music + outro (👑 15).
- **🤖 Gemini API key panel** (Settings): optional own key stored only on the device; with a key, Chat Director uses real AI to write the project; without it, free template intelligence runs. Public-site key safety warning is shown in the UI.
- Menu: Chat Director, Flow Studio, Prompt Studio, AI Director, 3D Studio, Code Lab, Tools, Crowns, Settings. Dashboard hero: "One app. Chat it. Film it."
- Honest limit: no built-in AI model and no true cinematic 3D generation on this free static site — Flow Studio writes the prompts, clips come from your generator/API, and the film is assembled + exported here. Direct generation needs a server/API version.

## Update — 🤖 AI Council (Multi-AI Engine)
- **AI Council page** (after Chat Director): ChatGPT (OpenAI), Gemini (Google), Grok (xAI) and DeepSeek provider cards — API key (password field), editable model, enable/disable toggle, real "Test connection" call, status dot. Keys live only in this browser's localStorage and are never committed to GitHub. Big safety warning in the UI: a public site cannot fully protect keys; use spending limits and move to a server before public launch.
- **Real provider adapters**: OpenAI/DeepSeek/Grok via OpenAI-compatible `chat/completions` with Bearer auth; Gemini via `generateContent` with `x-goog-api-key`. Timeout + honest error messages (401/403/404/429/network/CORS) with automatic fallback to the next AI.
- **Council pipeline with live log**: 🧭 Planner (DeepSeek first) → ✍️ Script Writer (ChatGPT/Gemini) → 🎬 Scene Director (Gemini/Grok, consistent character, 2D + 3D visual prompts, camera) → 🔍 Reviewer (remaining AI). Result lands in Flow Studio + Prompt Studio with "Make motion video now" and "Copy 3D prompts". No keys = free template pipeline (honest label). Chat Director runs the same Council.
- **Video generation hooks**: every Flow Studio scene has **🎥 Generate clip** (Auto / Gemini Veo / Grok Imagine) with configurable model + endpoint in AI Council. Veo uses `predictLongRunning` + operation polling + URI download; Grok uses `/v1/videos/generations` + `request_id` polling. Needs video API access/billing on your account; otherwise copy the prompt into Google Flow / Grok Imagine and upload the clip.
- **Crowns**: API Council run 👑 20 (template free, refunded if every provider fails), Generate clip 👑 15 (refunded on failure). Your providers' own API charges are separate from crowns.
- Tested headless (phone size) with mock fetch: 36/36 pass on source and minified dist — adapter URLs/headers/bodies, 4-step pipeline log, DeepSeek-401 fallback, template pipeline, Chat Director council project, Veo + Grok clip generation/polling/attach, page regression, console errors 0. **Not tested with real API keys** — real calls depend on your keys, billing, model access and each provider's browser/CORS policy.
