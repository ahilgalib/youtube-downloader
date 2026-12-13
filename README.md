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

## Voice recorder

`public/recorder.html` is a separate, self-contained voice recorder and voice-over studio (open **http://localhost:3000/recorder.html**). It needs no server: everything, including the audio processing, runs in the browser, so you can host it on any static host (GitHub Pages, Cloudflare Pages, Netlify). The microphone only works over `https://` or `localhost`.

- Record, pause, resume, cancel, with a live waveform and timer
- **Studio voice**, applied automatically when you stop recording (or to any audio file you import):
  - Noise removal: learns the background noise from the quiet moments and removes it, and quiets the gaps between words
  - Voice clear: removes rumble and muddiness, adds presence and air, tames harsh "s" sounds
  - Auto level: evens out loud and quiet parts, then gently compresses
  - Pro loudness: −16 LUFS (the usual voice-over and podcast level) with a −1 dB peak limiter
  - Trim the silence at the start and end
  - Voice changer: normal, deep, thin, male, female, child, or custom pitch, formant (voice character) and bass
- Every recording keeps both the studio version and the original, so you can compare them and re-process with other settings
- Download as MP3, WAV or the original WebM/OGG/M4A, at 64 to 256 kbps
- Pick the microphone, mono or stereo, and the browser's own noise suppression, echo cancellation and auto gain (off by default, the studio does a better job)
- Recordings are kept in the browser (IndexedDB) after a reload, with rename and delete (with undo)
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
