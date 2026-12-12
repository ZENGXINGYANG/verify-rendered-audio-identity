# verify-rendered-audio-identity

**Version:** v0.1.0 · **Last updated:** 2026-12-04

A small skill for anyone who renders videos with sound effects and music: **verify the rendered audio track belongs to that video — before you accept the render.**

## Use when

- Before you accept a rendered video whose timeline carries sound effects or music.
- When a render's acceptance rests on video, subtitle, and transcript checks without an audio identity count.
- When the render was re-exported, re-timed, or rebuilt from a project that holds several videos' timelines.

## The problem

Six of nine acceptance items can pass while the audio track belongs to another video. In one real case a re-export reused the wrong editing project — only the video track was replaced, and the music and effects stayed the other video's mix. Container, volume, subtitles (23/23), transcript, and video identity all passed. Only the audio items caught it: the music measured −26.97 dB against a −26.1 dB design, only 4 of the 20 expected effect positions showed a detection — all four the other video's effects coinciding in position, 0 truly present by the video's own timeline — 16 missing, and all 5 of the other video's exclusive effects present. The audio identity check is the part of acceptance that catches a wrong timeline; a render judged on the passing items alone would have gone to upload carrying another video's audio.

## The fix

Four habits, in order:

1. **Build the expected audio inventory.** List every effect the timeline should contain, with the expected music level and total duration beside it — tied to this video only.
2. **Extract the audio from the render.** Pull the audio track out of the rendered file and measure that, not the source mix or the project timeline; transcribe it and read the words instead of trusting duration and silence checks alone.
3. **Compare the render against the inventory.** Count how many expected effects are present, list any missing effect by name, compare the measured music level and duration with the expected values, and check for effects that belong only to another video.
4. **Accept or reject on identity.** Accept only when the effect count matches, no foreign effect is present, and the music level and duration match; record the count, the level, the duration, and the transcript check with the decision.

## Example

A re-exported video passes six of nine acceptance items — container, volume, subtitles, transcript, video identity — while its audio track is another video's mix. An audio identity check extracts the render's audio and finds only 4 of the 20 expected effect positions showing a detection, all four the other video's effects coinciding in position, with all 5 of the other video's exclusive effects in place and the music 0.87 dB off design. The render is rejected; after the mix is fixed and re-exported, the new export passes with 20 of 20 effects present, no foreign effect, and music −26.17 dB against a −26.1 dB design (−26.18 dB in the trimmed file that passed all nine items).

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r verify-rendered-audio-identity ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r verify-rendered-audio-identity ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `verify-rendered-audio-identity` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first. No skills directory path could be verified for Muse, so no path is given here.

## Contents

- `verify-rendered-audio-identity/SKILL.md` — the skill itself.

## Scope

- For: accepting rendered videos whose timelines carry sound effects or music, especially when acceptance rests on video, subtitle, and transcript checks alone.
- Not for: reviewing the video track, the subtitles, or the script itself — use a dedicated video or script check for those.

## Origin

Distilled from a real miss: a re-export reused the wrong editing project (the other video's project instead of this video's own) and came out with the other video's entire audio mix — music −26.97 dB against a −26.1 dB design, 4 of 20 effect positions detected (all coincidental overlaps, 0 truly present), 16 missing, all 5 of the other timeline's exclusive effects present. Six of nine acceptance items passed; only the audio identity items caught it, and the file was declared void before upload. The fix — inventory first, extract from the render, count against the inventory, accept only on identity — is the check that caught the swap, and the fixed mix passed 20 of 20 with music −26.17 dB against a −26.1 dB design (−26.18 dB in the trimmed file that passed all nine items).

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
