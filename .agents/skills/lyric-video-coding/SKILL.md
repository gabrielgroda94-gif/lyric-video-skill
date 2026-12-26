#!/usr/bin/env bash
set -euo pipefail

AUDIO="${1:-This Heart Its Yours.mp3}"
OUT="${2:-out/lyric-video.mp4}"
BG="${3:-}"
SUBS="${4:-}"
TITLE="${5:-This Heart Its Yours}"

mkdir -p "$(dirname "$OUT")"

if [[ -n "$BG" && -f "$BG" ]]; then
  VIDEO_INPUT=(-loop 1 -framerate 30 -i "$BG")
  BASE_FILTER="[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1"
else
  VIDEO_INPUT=(-f lavfi -i "color=c=#1b1410:s=1080x1920:r=30")
  BASE_FILTER="[0:v]setsar=1"
fi

if [[ -n "$SUBS" && -f "$SUBS" ]]; then
  if [[ "$SUBS" == *.ass ]]; then
    VF="${BASE_FILTER},ass=${SUBS}[vout]"
  else
    VF="${BASE_FILTER},subtitles=${SUBS}:force_style='FontName=DejaVu Sans,FontSize=22,PrimaryColour=&H00E7F6FF,OutlineColour=&H80000000,BorderStyle=3,Alignment=2,MarginV=180'[vout]"
  fi
else
  SAFE_TITLE=$(printf '%s' "$TITLE" | tr -d ":'")
  VF="${BASE_FILTER},drawtext=fontfile=/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf:text='${SAFE_TITLE}':fontcolor=#f6e7d8:fontsize=56:x=(w-text_w)/2:y=(h-text_h)/2:box=1:boxcolor=black@0.45:boxborderw=24[vout]"
fi

ffmpeg -y \
  "${VIDEO_INPUT[@]}" \
  -i "$AUDIO" \
  -filter_complex "$VF" \
  -map "[vout]" -map 1:a \
  -c:v libx264 -preset fast -crf 22 -pix_fmt yuv420p \
  -c:a aac -b:a 192k \
  -shortest \
  "$OUT"
