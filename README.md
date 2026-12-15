# RAWmakase Web Gallery

<p>
  <a href="https://github.com/pch/rawmakase"><img src="docs/images/rawmakase.svg" width="72" height="72" alt="RAWmakase"></a><br>
  <sub>An extension for <a href="https://github.com/pch/rawmakase">RAWmakase</a>, made separately from the app.</sub>
</p>

Export from [RAWmakase](https://github.com/pch/rawmakase) straight into a client gallery: a full-screen cover, a grid of the photos, a full-screen viewer with a slideshow, and favorites your client sends back.

**[See the live demo](https://boredmarcin.github.io/rawmakase-gallery/)**

![A gallery's cover in the Light design](docs/images/cover.jpg)

The gallery is plain HTML, CSS and JavaScript in a `gallery` folder beside the exported photos. It opens from disk or from any web host, needs no server and loads nothing from elsewhere (Montserrat is included, under the SIL Open Font License).

## What the client gets

- A cover with the title, the date and the photographer's name; the photo with the yellow label is the cover.
- The photos in a masonry grid, an even grid or one per row, sized for the web (2400 px in the viewer, 800 px in the grid).
- A full-screen viewer: arrow keys and swipes, download, slideshow.
- Favorites: a heart on each photo, a Favorites tab, and Send favorites, which copies the list of file names or opens an e-mail to you.
- Nothing to install, no account, no tracking.

![The grid](docs/images/grid.jpg)

## Designs

| Light | Dark |
|---|---|
| ![Light](docs/images/design-light.jpg) | ![Dark](docs/images/design-dark.jpg) |
| White, a full-screen cover, the title at its bottom left. | Near black, so the photos stand out. |

| Classic | Split |
|---|---|
| ![Classic](docs/images/design-classic.jpg) | ![Split](docs/images/design-split.jpg) |
| Warm off-white and a serif title in the middle of the cover. | The cover photo on one half, the title beside it. |

| Minimal | |
|---|---|
| ![Minimal](docs/images/design-minimal.jpg) | |
| No cover photo: a small title over the photos. | |

## Use

1. In RAWmakase, Preferences > Extensions > Add Extension > From GitHub… with `https://github.com/boredmarcin/rawmakase-gallery` (or `rawmakase extensions install https://github.com/boredmarcin/rawmakase-gallery`). A `.rmext` from the releases installs with Add Extension > From File… as well.
2. In Export…, choose Send To > Web Gallery and fill in its options:
   - **Title**: empty uses the export folder's name.
   - **Date**: empty uses when the photos were taken.
   - **Author** and **Contact e-mail**: on the cover, and where favorites are sent.
   - **Design**: Light (white, a full-screen cover), Dark, Classic (warm white, a serif title in the middle of the cover), Split (the cover photo on one half, the title beside it) or Minimal (no cover photo).
   - **Layout**: Masonry, Grid or Column.
3. Export JPEGs. The photo with the yellow label is the cover; without one, the first photo is.

Needs RAWmakase 0.9 or later (extension api 4).

## Build

```
cargo rawmakase build
cargo rawmakase package
```

`rawmakase-gallery-cli <folder> -o <out> --title … --layout masonry|grid|column --design light|dark|classic|split|minimal` builds a gallery from a folder of JPEGs without RAWmakase.

## Demo photos

The photos in the demo and on this page are under CC0, from Unsplash through Wikimedia Commons, by Eric Alves, Gianni Scognamiglio, Cayton Heath, Brooke Cagle, Wu Jianxiong, Sweet Ice Cream Photography, Anne Edgar, Daniel Suarez Photography, Petr Ovralov, Tamara Menzi, Ben Rosett, photo-nic.co.uk, Josh Applegate and Thorn Yang. Every photo with its author and source: [docs/PHOTOS.md](docs/PHOTOS.md). Emma & James are made-up names.

## License

MIT. The bundled Montserrat font is under the SIL Open Font License 1.1 (`assets/fonts/OFL.txt`). The RAWmakase logo in `docs/images/rawmakase.svg` comes from [pch/rawmakase](https://github.com/pch/rawmakase) (MIT, RAWmakase contributors).
