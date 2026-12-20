# aliebrahiminiya01.github.io

Personal site of **Ali EbrahimiNiya** — live at **[aliebrahiminiya01.github.io](https://aliebrahiminiya01.github.io)**.

A single static page: plain HTML and CSS, no JavaScript and no build step. Projects are laid out like a
paper, with numbered figures, captions and a results table. It follows the system light/dark setting and
uses Newsreader, Geist and Geist Mono from Google Fonts.

## MRI review analysis

[Tumor core volume error across MRI datasets](https://aliebrahiminiya01.github.io/#glioma-volume-qc)
compares 2D U-Net and 3D SegResNet on BraTS-Africa and OpenNeuro. The study summary
is in the `glioma-volume-qc` section of `index.html`. [Analysis notebook and aggregate results](https://github.com/aliebrahiminiya01/glioma-volume-qc).

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Structure

```text
index.html       the page
404.html         page-not-found
assets/css/      styles
assets/img/      project figures, favicon and social preview image
```
