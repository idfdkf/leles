# Tulip Bouquet Animation

A Python animation of a pink tulip bouquet, ending with an envelope opening and showing this message:

> I love you wiku! Happy 1 year and 3 months of love!

## Requirements

- Python 3.10+
- pygame
- numpy
- imageio with FFmpeg (needed only for MP4 export)

## Setup

```bash
py -m pip install -r requirements.txt
```

## Run

```bash
py tulip_bouquet.py
```

## Controls

- **Space** — pause or resume
- **R** — restart
- **S** — export a social-friendly MP4
- **Shift + S** — export a lossless MP4
- **Esc** — quit or cancel an export

Exported videos are saved in a `video` folder next to the project folder.

## Higher resolution

You can set a larger render scale when launching:

```bash
py tulip_bouquet.py --scale 2
```

## Note

This repository stores the Python source code. It does not run the desktop animation directly in a browser. Run it on a computer with Python installed.
