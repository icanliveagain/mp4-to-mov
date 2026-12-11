# Mobile video converters

Two mobile-friendly web pages that convert videos right in the browser. Nothing is uploaded.

## MP4 to MOV
https://icanliveagain.github.io/mp4-to-mov/

Rewrites the file-type header as QuickTime, so the video and audio are copied as-is: instant, even for large files, with no quality loss.

## MP4 to 8-bit H.264
https://icanliveagain.github.io/mp4-to-mov/h264/

Re-encodes any video the browser can decode (HEVC, 10-bit, HDR, VP9, AV1…) to 8-bit H.264 High profile, 4:2:0, BT.709 limited range, using the device's hardware encoder through WebCodecs. Audio is kept. Files that are already 8-bit H.264 are copied without re-encoding unless you choose otherwise. Needs iOS 16.4+ Safari, or a recent Chrome or Edge.

Built with [Mediabunny](https://github.com/Vanilagy/mediabunny) (MPL-2.0); its unmodified build and license are in `h264/`.
