# sound2art

One equation that combines more than twenty techniques from The Coding Train (Julia and Mandelbrot sets, superformula, Fourier epicycles, spirograph, Lissajous, phyllotaxis, noise, Voronoi, Truchet tiles, Lorenz attractor and more) into a single picture. The picture loops seamlessly every 8 seconds.

Everything is one file, `index.html`, with no build step. Open it in a browser, or serve the repository with GitHub Pages.

## What it does

- Switch each technique on or off. The formulas under the picture follow your selection.
- Cross-coupling lets Voronoi, metaballs, Truchet, Lorenz, the cellular automaton and the prime spiral feed the core of the equation.
- Sound and light drive the picture: pick a sound file and press play (bass, mids and treble move the shape), or take or pick a photo (hue, brightness and contrast set the colour and the warp).
- Export the picture as PNG, as an animated GIF of exactly one loop, or as a video (MP4 where the browser can record it, otherwise WebM).

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

KaTeX (formulas) and the GIF encoder (gifenc) are loaded from a CDN, so an internet connection is needed.

## Idea for later

Live microphone and camera input, instead of a picked file. That works on a normal web page (served over HTTPS or localhost) with `getUserMedia`.
