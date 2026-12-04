# progressbar-static

![Progress](https://progress-bar.demolab.com/img/25.svg)
![Progress](https://progress-bar.demolab.com/img/50.svg)
![Progress](https://progress-bar.demolab.com/img/100.svg)

Static SVG progress bars for every whole percentage from **0% to 100%**, hosted on GitHub Pages.

These images are generated from the design in [guibranco/progressbar](https://github.com/guibranco/progressbar). That project also supports dynamic links (where the percentage is computed on request), but this project was created as a replacement while their service was down. This repository pre-generates every value as a plain static file, so it doesn't rely on Vercel or Render usage limits.

## Usage

Each image is available at:

```
https://progress-bar.demolab.com/img/<percentage>.svg
```

where `<percentage>` is a number from `0` to `100`. For example:

| Percentage | URL                                          | Preview                                                   |
| ---------: | -------------------------------------------- | --------------------------------------------------------- |
|         1% | https://progress-bar.demolab.com/img/1.svg   | ![Progress](https://progress-bar.demolab.com/img/1.svg)   |
|        50% | https://progress-bar.demolab.com/img/50.svg  | ![Progress](https://progress-bar.demolab.com/img/50.svg)  |
|       100% | https://progress-bar.demolab.com/img/100.svg | ![Progress](https://progress-bar.demolab.com/img/100.svg) |

### Markdown

```markdown
![Progress](https://progress-bar.demolab.com/img/75.svg)
```

### HTML

```html
<img src="https://progress-bar.demolab.com/img/75.svg" alt="75%" />
```

## Styles

The progress bars are available in four styles, each in its own directory:

| Style         | Directory       | Preview                                                            |
| ------------- | --------------- | ------------------------------------------------------------------ |
| Flat          | `img`           | ![Progress](https://progress-bar.demolab.com/img/25.svg)           |
| Square        | `square`        | ![Progress](https://progress-bar.demolab.com/square/50.svg)        |
| Plastic       | `plastic`       | ![Progress](https://progress-bar.demolab.com/plastic/75.svg)       |
| For-the-badge | `for-the-badge` | ![Progress](https://progress-bar.demolab.com/for-the-badge/100.svg) |

## Regenerating the images

The SVGs are produced by `generate_svgs.py`:

```bash
python3 generate_svgs.py .
```

This writes `0.svg` through `100.svg` into the given directory (the current directory if none is given). The fill width is `percentage × 0.9` pixels on a 90 × 20 px bar.

## Credits

Based on the work of [guibranco/progressbar](https://github.com/guibranco/progressbar).
