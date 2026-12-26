---
name: lyric-video-coding
description: Generate vertical 9:16 lyric videos from MP3 audio, optional cover artwork, and SRT/ASS captions using FFmpeg.
---

# Lyric Video Coding Skill

## Inputs
- Audio file: `This Heart Its Yours.mp3` (or user-specified MP3)
- Optional background image: `cover.jpg` / `cover.png` (1080x1920 recommended)
- Optional synced lyrics: `lyrics.srt` or `lyrics.ass`
- Output: `out/lyric-video.mp4` (H.264 + AAC, 1080x1920, 30fps)

## Rules
1. Always output `yuv420p` so mobile galleries and Shorts/Reels/TikTok play it cleanly.
2. Use `-shortest` so video duration matches the audio track.
3. Escape subtitle paths properly when using FFmpeg `subtitles` or `ass` filters.
4. Prefer `lyrics.ass` when styling/position control is needed; fall back to `drawtext` only for static title cards.
5. 
