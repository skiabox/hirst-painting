# 🎨 Hirst-Inspired Dot Painting

<div align="center">

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![uv](https://img.shields.io/badge/managed%20with-uv-DE5FE9?style=for-the-badge)
![Turtle](https://img.shields.io/badge/Turtle-Graphics-2E8B57?style=for-the-badge)
![Colorgram](https://img.shields.io/badge/Colorgram-Palette-FF6F61?style=for-the-badge)

🔴 🟠 🟡 🟢 🔵 🟣

**Turn the colors of a photograph into a bright, one-of-a-kind dot painting.**

</div>

## ✨ About the project

This small Python art project creates a colorful painting inspired by Damien Hirst's famous spot paintings. It reads the included [`image.jpg`](image.jpg), extracts a palette of 30 colors with `colorgram.py`, and asks Python's built-in Turtle graphics module to paint a **10 × 10 grid** of dots.

Every run randomly chooses from the extracted palette, so the arrangement of the 100 dots changes each time. The finished artwork stays on screen until you click the Turtle window.

## 🖼️ How it works

1. `colorgram.py` extracts 30 RGB colors from the source image.
2. Turtle switches to RGB color mode and moves to the lower-left starting position.
3. A hidden, high-speed turtle paints 100 dots, each 20 pixels wide and spaced 50 pixels apart.
4. After every tenth dot, the turtle moves up one row and returns to the left.
5. The window remains open until it is clicked.

## 🎨 A little Hirst history

[Damien Hirst](https://www.tate.org.uk/art/artists/damien-hirst-2308) is a British contemporary artist, born in Bristol in 1965, who rose to prominence in the late 1980s as part of the generation associated with the Young British Artists. His practice spans painting, sculpture, drawing, and installation, often exploring life, death, science, belief, and value.

Hirst began making his **spot paintings** in the 1980s. These works use orderly grids of colored circles, balancing repetition and precision with energetic color combinations. This program is a playful educational tribute to that visual idea; it is not an original Damien Hirst artwork.

## 🚀 Run with `uv`

This repository uses [`uv`](https://docs.astral.sh/uv/) for fast Python version and dependency management. The committed `uv.lock` file keeps installations reproducible.

### Prerequisites

- [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
- A desktop environment that can display a Turtle/Tk window

Python **3.12 or newer** is declared in `pyproject.toml`; `uv` can install a compatible Python version automatically if needed.

### Setup and launch

Clone the repository, enter its directory, and run:

```bash
uv sync
uv run python main.py
```

`uv sync` creates the project environment and installs the locked dependencies. `uv run` then starts the painting script inside that environment.

> [!TIP]
> Keep `image.jpg` beside `main.py`. Replace it with another JPEG using the same filename to generate a palette from your own image.

## 🧩 Project structure

```text
.
├── main.py          # Palette extraction and Turtle drawing logic
├── image.jpg       # Source image for the color palette
├── pyproject.toml  # Project metadata and dependencies
├── uv.lock         # Reproducible dependency lockfile
└── README.md
```

## 🛠️ Built with

- [Python](https://www.python.org/) and its built-in `turtle` module
- [colorgram.py](https://pypi.org/project/colorgram.py/) for color extraction
- [Pillow](https://python-pillow.org/), installed transitively by `colorgram.py`
- [uv](https://docs.astral.sh/uv/) for environment and dependency management

## 🌈 Ideas to try

- Replace `image.jpg` with a favorite photo.
- Change `number_of_dots` or the grid spacing in `main.py`.
- Experiment with dot sizes and Turtle background colors.
- Seed Python's random generator to reproduce a particular arrangement.

---

<div align="center">

Made with 🐍, 🐢, and a whole palette of color.

</div>
