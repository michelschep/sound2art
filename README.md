# sound2art

One equation that combines more than twenty techniques from The Coding Train (Julia and Mandelbrot sets, superformula, Fourier epicycles, spirograph, Lissajous, phyllotaxis, noise, Voronoi, Truchet tiles, Lorenz attractor and more) into a single picture. The picture loops seamlessly every 8 seconds.

Everything is one file, `index.html`, with no build step. Open it in a browser, or serve the repository with GitHub Pages.

## What it does

- Switch each technique on or off. The formulas under the picture follow your selection.
- Cross-coupling lets Voronoi, metaballs, Truchet, Lorenz, the cellular automaton and the prime spiral feed the core of the equation.
- Sound and light drive the picture: use the live microphone (bass, mids and treble move the shape) and the live camera (hue, brightness, contrast and movement set colour and warp). Both need HTTPS or localhost, so they work on GitHub Pages. Nothing is recorded or uploaded. You can also pick a sound file or a photo instead.
- Export the picture as PNG, as an animated GIF of exactly one loop, or as a video (MP4 where the browser can record it, otherwise WebM).

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

KaTeX (formulas) and the GIF encoder (gifenc) are loaded from a CDN, so an internet connection is needed.
