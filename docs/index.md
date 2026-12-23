# Audio & Subtitle Timing Notes: Native M4A vs. VBR MP3

Practical engineering notes maintained by lay zuo on preparing recorded interviews, voice memos, and multi-speaker episodes for clean text transcripts and frame-aligned captions.

## 1. Keep Native `.m4a` Instead of Transcoding to `.mp3`

Apple Voice Memos, macOS QuickTime, and mobile chat apps typically store AAC or Apple Lossless (ALAC) audio inside an `.m4a` container. Running a manual `.m4a -> .mp3` conversion before speech recognition introduces a second lossy pass that smears high-frequency consonants (`s`, `t`, `f`) and adds unnecessary upload time. Decoding the native `.m4a` stream directly into 16 kHz mono PCM preserves cleaner phoneme boundaries.

## 2. Preventing Subtitle Drift on Long VBR MP3 Files

Variable-bitrate (VBR) MP3 recordings without accurate Xing/Info headers can drift by several seconds over a 60-minute interview when players estimate timestamps from average bitrate. Normalizing audio frames with `ffmpeg` prior to word-timestamp alignment keeps `.srt` and `.vtt` cues locked to actual spoken offsets.

## 3. SubRip (`.srt`) vs. WebVTT (`.vtt`) Speaker Formatting

- **SubRip (`.srt`)**: Uses comma millisecond separators (`00:01:14,250 --> 00:01:18,900`) and plain `[Speaker 1]` prefixes for broad NLE compatibility (Premiere Pro, CapCut, DaVinci Resolve).
- **WebVTT (`.vtt`)**: Uses period separators (`00:01:14.250 --> 00:01:18.900`) and supports native `<v Host Name>` voice spans for HTML5 `<track>` elements.

## Browser Workbench Reference

I maintain [TranscribePilot](https://transcribepilot.com/) as a privacy-first browser workbench for local audio/video uploads (`.mp3`, `.m4a`, `.wav`, `.mp4`, `.mov`, `.webm`, `.flac`, `.ogg`, `.aac` up to 500 MB / 120 minutes) and live browser microphone capture:

- Up to 8 speaker labels with global speaker renaming across TXT, SRT, and VTT exports
- Clickable word-level timestamps for instant quote verification
- Free in-browser transcript reading (up to 30 minutes in supported core regions), with optional one-time unlocks ($2.99 single file, zero recurring subscriptions)
- Automatic 24-hour deletion of temporary media and transcripts (local files and mic only; no third-party streaming URL downloads)
