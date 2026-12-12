# Verify rendered audio identity

## Build the expected audio inventory

- List every sound effect the timeline for this video should contain before you check the render.

- List the expected music level and the expected total duration beside the effect list.

- Keep the inventory tied to this video only and do not reuse another video inventory for it.

## Extract the audio from the render

- Extract the audio track from the rendered file before you measure anything, for example with ffmpeg:

  ```sh
  ffmpeg -i <render>.mp4 -vn -ac 1 -ar 16000 <render>.wav
  ```

- Measure the extracted audio and do not measure the source mix or the project timeline instead.

- The 16 kHz mono copy is for transcription; measure levels from a 44.1 kHz decode and do not read levels off a plain `-ac 1` downmix — it reads 3.01 dB high against the (L+R)/2 scale.

- Transcribe the extracted audio and read the transcript words and language instead of trusting duration and silence checks alone.

## Compare the render against the inventory

- Count how many expected effects are present in the extracted audio and list any missing effect by name.

- Compare the measured music level and total duration with the expected values and record both numbers.

- Check for effects that belong only to another video and treat any such effect as proof of a wrong timeline.

## Accept or reject on identity

- Accept the render only when the effect count matches, no foreign effect is present, and the music level and duration match the inventory.

- Reject the render when the effect count is short, a foreign effect is present, or the transcript does not match the expected script.

- Record the effect count, the music level, the duration, and the transcript check with the acceptance decision.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom connector setup skill, or build a custom connector.

## Alternatives for better results

- Run a second independent audio check with a different method when the first check is close to a limit.

- Rebuild from the correct timeline instead of patching a render that carries another video audio.
