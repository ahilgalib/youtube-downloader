# YouTube Downloader

A minimal, clean YouTube video and audio downloader. **For educational purposes only.**

Built with Node.js + Express, [yt-dlp](https://github.com/yt-dlp/yt-dlp) and ffmpeg (bundled through `ffmpeg-static`). yt-dlp downloads itself the first time you run the app and updates itself on every start after that.

## Features

- **Video:** any available resolution (144p to 8K), MP4 / MKV / WEBM, codec choice (H.264, VP9, AV1), max FPS
- **Audio:** MP3, M4A, OPUS, FLAC, WAV or the original stream, at 96 to 320 kbps or best VBR
- **Advanced options**
  - Trim: download only part of a video (`1:30` to `2:45`)
  - Embedded subtitles, including auto-generated ones, in any language
  - Embedded thumbnail, metadata and chapters
  - SponsorBlock: remove sponsors, intros, outros and self-promos
  - Custom filename template (`%(title)s - %(channel)s`, and so on)
  - Speed limit
  - Exact format ID picker with the full format table (for example `137+140`)
- Live progress with speed and ETA
- Automatic light and dark mode, works on phones

## Run it

You need [Node.js 18+](https://nodejs.org).

```bash
git clone https://github.com/ahilgalib/youtube-downloader.git
cd youtube-downloader
npm install
npm start
```

Then open **http://localhost:3000**.

On Windows you can also just double-click **`start.bat`**.

### Get a public link (Cloudflare Tunnel)

Double-click **`share.bat`**. It installs everything it needs, starts the server and prints a public `https://xxxx.trycloudflare.com` link that works from any phone or computer. The link works only while that window is open and your PC is on, and you get a new link each time you run it.

## Voice studio

`public/recorder.html` is a separate, self-contained voice-over studio (open **http://localhost:3000/recorder.html**). It needs no server: recording and all the audio processing run in the browser, nothing is uploaded, so you can host it on any static host (GitHub Pages, Cloudflare Pages, Netlify). The microphone only works over `https://` or `localhost`.

- **Record**: pause, resume, cancel, live waveform, optional 3 or 5 second count-in
- **Script / teleprompter**: paste your script and it scrolls by itself while you record (speed and text size adjustable)
- **Mic test**: measures your room noise, speech level and the gap between them, warns about clipping, and gives tips
- **Monitor**: hear yourself through headphones with the studio EQ and compression while you record
- **Sound presets**, applied automatically when you stop recording (or to any audio file you import):
  - RJ / radio: warm bass, dense compression, bright and close, −14 LUFS
  - Podcast (−16 LUFS), YouTube (−14), narration (deep and calm, −16), advert (punchy, −14), natural (clean only)
  - Audiobook: meets the ACX/Audible rules (−18 to −23 dB RMS, peaks under −3 dB, noise floor under −60 dB, room tone at the start and end); each take shows ACX ✓/✗
  - Or pick a loudness target yourself: −14, −16, −19, −23 LUFS (EBU R128 broadcast) or ACX
- **Cleanup**: noise removal (learns the background from quiet moments), mouth-click removal, breath reduction, voice clear (EQ and de-esser), auto level and compression, long-pause shortening, silence trim
- **Voice changer**: normal, deep, thin, male, female, child, or custom pitch, formant (voice character), bass, presence, warmth and compression
- **Effects**: room, hall, echo, phone/radio
- **Music and jingles**: built-in royalty-free beds (calm, upbeat, news) that duck automatically under your voice, intro and outro jingles (whoosh, chime, stinger), or your own music and jingle files
- **Editor**: zoomable waveform, select, play, cut, keep only the selection, undo; edits are non-destructive and are applied before processing
- Every take keeps both the studio version and the original, with its loudness and peak shown, and can be re-processed with other settings ("process all" does every take)
- Download as MP3 (128 to 320 kbps), WAV or the original WebM/OGG/M4A, or every take at once as a ZIP
- Takes and settings are kept in the browser (IndexedDB) after a reload, with rename and delete (with undo)
- Shortcuts: `Space` record/stop, `P` pause, `Esc` cancel

## Notes

- This needs a server, because browsers can't download from YouTube directly. It won't run on GitHub Pages. To host it, you can use any Node host that allows binaries (a VPS, Render, Railway, Fly.io).
- Downloaded files are kept in `downloads/` and cleared after 1 hour.
- If a download suddenly fails, YouTube probably changed something. Restart the app so yt-dlp updates itself.

## Disclaimer

This project is for learning purposes only. Respect copyright and the [YouTube Terms of Service](https://www.youtube.com/t/terms). Only download content you own or have permission to use.

---

### বাংলা

**শুধুমাত্র শিক্ষামূলক উদ্দেশ্যে।** Node.js ইনস্টল করে `npm install` তারপর `npm start` চালান (Windows-এ `start.bat` ডাবল-ক্লিক করলেই হবে), তারপর ব্রাউজারে http://localhost:3000 খুলুন। লিংক পেস্ট করুন, রেজুলেশন বা অডিও ফরম্যাট বেছে নিন, তারপর Download চাপুন।
