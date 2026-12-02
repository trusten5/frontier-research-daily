# Frontier Research, Daily — project page

A one-page site about [Frontier Research, Daily][app], my E190BO final
project: a daily feed of new arXiv papers, chosen for the reader and explained
in plain language, with the paper on one side and a chat about it on the
other.

Published with GitHub Pages at
<https://trusten5.github.io/frontier-research-daily/>.

The app itself lives in [trusten5/research-aggregator][repo] and runs at
<https://research-aggregator-production.up.railway.app/>.

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The whole page. Seven sections, in the order the brief asked for. |
| `style.css` | The app's own palette and type, so the two read as one thing. |
| `images/app-*.jpg` | Screenshots taken from the running app on 1 December 2026. |
| `images/design-v1.jpg`, `design-v2.jpg` | The feed before and after the restyle, same width and content. |
| `images/review-*.jpg` | Photographs from the class design review, 18 November 2026. |
| `images/demo-poster.jpg` | A frame from the recording, used as the video's poster. |
| `video/demo.mp4` | The demo, re-encoded from a 136 MB screen recording to 7.7 MB. |

No framework and no build step. Open `index.html`, or serve the folder with
`python3 -m http.server` to check it over HTTP.

## Notes

- The two families are Newsreader and Public Sans, loaded from Google Fonts,
  with `Georgia, serif` and `system-ui` behind them.
- The video is self-hosted rather than on YouTube. The original recording was
  136 MB, over the 100 MB per-file limit on GitHub Pages, so it was scaled to
  1512px wide and encoded at CRF 26 with the audio track dropped — the
  recording is silent. The reader's email address, which the app shows in
  its masthead, is pixelated in the top-right corner throughout.
- Everything the page claims about the app describes what is actually built
  and running, not what the spec says next. Where the two differ, the page
  says so.

[app]: https://research-aggregator-production.up.railway.app/
[repo]: https://github.com/trusten5/research-aggregator
