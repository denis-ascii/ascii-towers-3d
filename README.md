# ASCII Towers 3D

The Leaning Tower of Pisa and the Eiffel Tower, drawn entirely with text characters. Each scene is a single HTML file: plain JavaScript and WebGL 2, no libraries, no images, nothing to install.

| Pisa | Eiffel |
|---|---|
| ![ASCII Pisa 3D](media/pisa.gif) | ![ASCII Eiffel 3D](media/eiffel.gif) |
| [Live demo](https://denis-ascii.github.io/ascii-towers-3d/pisa/) · [code](pisa/index.html) | [Live demo](https://denis-ascii.github.io/ascii-towers-3d/eiffel/) · [code](eiffel/index.html) |

## Run it

Download the repo and double-click `pisa/index.html` or `eiffel/index.html`. It works offline in any recent browser with WebGL 2.

- **Pisa:** dusk falls and the tiers light up one by one. Click a floor (or press 1-8) to switch its light.
- **Eiffel:** the lights climb from the ground to the top, boats pass on the Seine. Click the sky to launch fireworks.
- **Both:** move the mouse to walk around the tower, scroll up to bring the sunset back. On a phone, drag sideways and down.

## How it works

The towers are built from math in 3D (columns, arches, lattice). Every frame the scene is rendered small, then a shader looks at each cell of the text grid and picks the character whose shape fits it best. The whole scene is code: open the file in any text editor and read it.

## More

- 3D flowers made the same way, with text: [ascii-flowers-3d](https://github.com/denis-ascii/ascii-flowers-3d)
- Make your own ASCII videos: [asciistudio.art](https://asciistudio.art)
- Instagram: [@denis.ascii](https://www.instagram.com/denis.ascii/)

## License

Free for personal use and learning. If you post a video, a screenshot or your own version, please credit **@denis.ascii**. Not for resale, and please keep the author notice in the code. See [LICENSE](LICENSE).
