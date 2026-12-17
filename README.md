# Muse Skill: AI Stream Clipper

An AI-agent skill for cutting long videos (podcasts, streams, VODs) into short vertical clips ready to post, with no paid API.

## What this skill covers
- Take the long video's transcript, then pick the strongest moments: punchlines, confessions, funny stories, curiosity hooks
- Score and rank every moment; never cut mid-sentence
- Cut vertical 1080x1920 clips with a blurred background and the original video centered, faces never cropped
- Big hook text in the first 3 seconds, grouped subtitles of at most 4 words in the lower third
- Frame QC: hook readable, subtitles clear of faces, audio present and in sync
- Proofread the automatic transcript, because brand names and foreign terms are often misheard and must be fixed by hand before posting

## How to use
Save the SKILL.md file in your agent's skill folder. Needs ffmpeg and local transcription such as faster-whisper; everything is free and runs offline.

## Notes
Written from cutting a real podcast: automatic transcripts mangle brand names, and the best moment is usually not the loudest one, but the one whose story is whole in 30 seconds.
