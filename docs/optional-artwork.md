# Optional: Episode Cover Art

Generate square cover art per episode (or one channel image) with any text-to-image API, and embed it into the MP3 during the re-encode the skill already performs.

## Provider

Any text-to-image API works — OpenAI Images, Stability, Venice, a marketplace API, or a local model. The skill doesn't depend on a specific one; wire in whichever you have a key for.

## Prompt Recipe

```
Podcast cover art: <one concrete visual metaphor drawn from the episode's core
idea, not the topic name>. <style: e.g. dark editorial, flat illustration,
isometric>. Single strong focal point, high contrast, readable as a small
thumbnail. Absolutely no text, no words, no letters, no numbers.
```

**"No text" is a hard rule** — AI-generated lettering is garbled and instantly discredits the episode. If you want a title on the art, overlay it yourself afterwards (PIL/ImageMagick), don't ask the image model.

## Processing Rules (the traps)

- **Verify the actual bytes, not the extension.** Several APIs return JPEG bytes even when you request/name PNG. Podcast apps validate content vs Content-Type; a JPEG-with-.png-name can fail silently. Always decode and re-save:

  ```python
  import io, base64
  from PIL import Image
  img = Image.open(io.BytesIO(image_bytes))     # whatever the API returned
  ```

- **Crop to square yourself.** Many APIs ignore size parameters and return landscape. Podcast artwork must be square — 1400×1400 minimum, 3000×3000 recommended:

  ```python
  w, h = img.size
  s = min(w, h)
  img = img.crop(((w - s) // 2, (h - s) // 2, (w + s) // 2, (h + s) // 2))
  img.save("artwork.png")
  ```

- **Embed during the re-encode** the skill already does in Phase 6 (the NotebookLM download needs re-encoding anyway — one ffmpeg pass does both):

  ```bash
  ffmpeg -y -i podcast-raw.mp3 -i artwork.png \
    -map 0:a -map 1 \
    -c:a libmp3lame -b:a 192k \
    -id3v2_version 3 \
    -metadata:s:v title="Album cover" \
    -metadata:s:v comment="Cover (front)" \
    podcast.mp3
  ```

- **If you also run the RSS add-on:** reference the artwork with item-level `<itunes:image>` tags. Podcast apps cache artwork **by URL** — replacing the image file behind the same URL rarely takes effect; use a new filename or a `?v=2` cache-buster when changing art.

- **Reuse channel art for same-series episodes.** Custom art per episode is only worth it when the topic differs visibly from the channel's theme — it saves API cost and avoids the caching mess above.

## Mechanical QA

After generation, before embedding: confirm the saved file is a real PNG (`PIL.Image.open(...).format == "PNG"`), square, ≥1400px, and larger than ~50 KB (tiny files are usually a failed/blank generation). Then look at it — regenerate (max 2 attempts, vary the prompt) if it contains text, a garbled subject, or a focal point that dies at thumbnail size.
