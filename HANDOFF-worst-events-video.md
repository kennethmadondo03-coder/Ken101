# Handoff: "Worst Events in History" — 30-second narrated video

## Status
All assets are **already generated** on Higgsfield (paid for, credits now 0).
Only the final stitch remains. The previous session could not download the
assets because its network policy blocked `d8j0ntlcm91z4.cloudfront.net`.

**Task for the new session:** download the 6 files below and assemble the
final MP4 locally with ffmpeg (command provided). No new generation needed.

## Assets

### Scene images (dark ink-wash illustration, 2048x1152, 16:9)
| File | Scene | URL |
|---|---|---|
| img1.png | Black Death | https://d8j0ntlcm91z4.cloudfront.net/user_3Eov6PlG12q1dNSNvuYpqT1wKMA/hf_20260702_080820_08c62552-2e7a-497c-a907-a17a12972460.png |
| img2.png | WWII / atomic bomb | https://d8j0ntlcm91z4.cloudfront.net/user_3Eov6PlG12q1dNSNvuYpqT1wKMA/hf_20260702_080822_34055f4e-5962-4437-a77e-d9f04d63c20e.png |
| img3.png | Remembrance candles | https://d8j0ntlcm91z4.cloudfront.net/user_3Eov6PlG12q1dNSNvuYpqT1wKMA/hf_20260702_080826_c3271bc2-2ae6-4b21-9af7-0f091bea2860.png |

### Narration (Seed Audio, voice "Sterling", WAV 24kHz)
| File | Duration | URL |
|---|---|---|
| a1.wav | 13.18s | https://d8j0ntlcm91z4.cloudfront.net/user_3Eov6PlG12q1dNSNvuYpqT1wKMA/hf_20260702_081102_a5d14572-abda-4d3f-add9-2d1614271668.wav |
| a2.wav | 8.83s | https://d8j0ntlcm91z4.cloudfront.net/user_3Eov6PlG12q1dNSNvuYpqT1wKMA/hf_20260702_081105_1b29dd85-c72f-4237-ba4c-1a294ca47410.wav |
| a3.wav | 12.14s | https://d8j0ntlcm91z4.cloudfront.net/user_3Eov6PlG12q1dNSNvuYpqT1wKMA/hf_20260702_081138_4b83e78b-9952-46e5-9f32-e0a347996bd4.wav |

### Script (already voiced)
1. "From the Black Death that wiped out nearly half of Europe, to famines and plagues that erased millions, history is scarred by catastrophe."
2. "The Second World War became the deadliest conflict ever, claiming over seventy million lives, ending with atomic fire over Hiroshima and Nagasaki."
3. "These are humanity's darkest chapters. We remember them not to despair, but so the world never repeats them again."

## Assembly command (Ken Burns zoom per scene, ~35s output)

```bash
ffmpeg -y \
 -loop 1 -t 13.7 -i img1.png -loop 1 -t 9.3 -i img2.png -loop 1 -t 12.6 -i img3.png \
 -i a1.wav -i a2.wav -i a3.wav \
 -filter_complex "\
[0:v]scale=2048:1152,zoompan=z='1+0.10*on/(25*13.7)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=25*13.7:s=1280x720:fps=25,format=yuv420p[v0];\
[1:v]scale=2048:1152,zoompan=z='1+0.10*on/(25*9.3)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=25*9.3:s=1280x720:fps=25,format=yuv420p[v1];\
[2:v]scale=2048:1152,zoompan=z='1+0.10*on/(25*12.6)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=25*12.6:s=1280x720:fps=25,format=yuv420p[v2];\
[3:a]apad=pad_dur=0.5[a0];[4:a]apad=pad_dur=0.5[a1];[5:a]apad=pad_dur=0.5[a2];\
[v0][a0][v1][a1][v2][a2]concat=n=3:v=1:a=1[v][a]" \
 -map "[v]" -map "[a]" -c:v libx264 -c:a aac -shortest worst_events.mp4
```

To hit exactly 30s instead of ~35s, add `atempo=1.14` to each audio chain
and shorten the image durations proportionally (11.8 / 8.2 / 11.0).

## Notes
- User preferences confirmed: English, faceless, 16:9. Voice: Sterling
  (user originally wanted Roman, but credits ran out mid-generation;
  user approved the complete Sterling set instead).
- A Higgsfield `explainer_video` assembly job (69ef6fd6-b257-4c0b-9afe-dfec88d9109d)
  was submitted with these assets but stayed stuck in "queued" — it does not
  accept still images. Don't retry that route; stitch locally.
- Deliver the final MP4 to the user with SendUserFile.
