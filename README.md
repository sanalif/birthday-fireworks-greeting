# Birthday fireworks greeting

Personalized static birthday greeting with an animated message sequence, canvas fireworks, background music and replay.

## Origin and attribution

Local documentation draft for `sanalif/Birthday-web`. The original repository name and existing source authorship are retained. This is a personal/learning web project; the reviewed snapshot does not establish original authorship of any upstream template or media. Preserve existing credits and verify asset permissions before redistribution.

## Features

- Canvas fireworks and responsive layout
- Sequential GSAP text and balloon animations
- SweetAlert2 music-consent dialog
- Personalized greeting, photo and replay control

## Technology and requirements

- GSAP 3.11.5 (CDN)
- SweetAlert2 11 (CDN; patch version not pinned)
- Google Fonts: Poppins
- Modern browser with Canvas and audio support

## Installation and run status

No installation or run procedure has been verified for this snapshot. Executable setup commands are intentionally withheld from this draft. Review the requirements and known limitations first; an isolated build or preview is needed before publishing a tested procedure.

## Known limitations and compile obstacles

Two generated closing span tags omit the final > (script/main.js:31 and :35). Audio playback promises are not handled and the audio element also requests autoplay. Main content starts hidden and lacks a CDN-failure fallback. Add reduced-motion support and review asset rights and template attribution before republishing.

## Source guide

- `README.md`
- `index.html`
- `script/main.js`
- `style/main.css`

## Inspection evidence

- `index.html:21`
- `index.html:285`
- `script/main.js:2`
- `script/main.js:31`
- `script/main.js:52`
- `style/main.css:24`

## Scope and licensing

Only the downloaded default branch (`main`) was inspected, not repository history. No source or remote GitHub changes were made. No license file was found in the collected snapshot; this draft does not select a license or grant reuse rights. Runtime remains untested.
## Repository identity

Current repository: `sanalif/birthday-fireworks-greeting`. Original repository identifier: `Birthday-web`. The original coursework context and contribution history are retained.
