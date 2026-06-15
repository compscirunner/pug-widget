# Pug — a Portal widget

A pug, looping on a clean white background, for the [Portal Widgets](https://github.com/compscirunner) host. Tagged with the topic `meta-portal-widget` so the host discovers it.

## What's here
- `index.html` — fullscreen white page that loops the video.
- `pug.webm` — the clip **processed for this widget**: chroma-keyed (green removed) and re-encoded to VP9 with an alpha channel at 720p. The Portal's Chromium WebView renders the transparency, so the pug sits on the page's white background.
- `meta-portal-widget.json` — the widget manifest (loads `https://leafrobotics.dev/pug-widget/`).

## Source & license
Original clip from [Pixabay](https://pixabay.com/videos/dog-pet-animal-cute-puppy-collar-356960/), used under the [Pixabay Content License](https://pixabay.com/service/license-summary/), which permits free use and adaptation into new works without attribution (credited here anyway). This repo ships only the **processed/derived** video (keyed + transcoded), not the original file.
