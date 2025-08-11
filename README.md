# old-photos-liquid

![license](https://img.shields.io/badge/license-MIT-green)

Help for working out who is in an unlabelled family photo. This repo is a Shopify theme section for owners of unlabelled photos, with the ai and deepfake detector widget on the page.

> Work in progress; see the roadmap.

## Setup

- [ ] Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- [ ] Create a page and pick the `face-check` template.
- [ ] Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## The embed code

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Good to know

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

Ask relatives; they usually know.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- App block version
- Locale strings
- Preset with intro copy

## See also

No GPU, no install: try the hosted Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## License

MIT
