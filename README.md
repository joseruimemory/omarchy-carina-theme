# Carina

A dark theme for [Omarchy](https://omarchy.org), from NASA's Roman Space Telescope image of the Carina Nebula Complex.

![Carina](preview.png)

*The preview shows the theme with two terminal windows: Neovim and a file tree.*

The colours were measured on the background photographs. The ground is the blue-violet of the cavity's shadow (`#160f25`), and the text is the cavity's pale blue (`#bccce2`). The terminal colours are cool and misty, periwinkle `#849dd9`, lavender `#d1b7fd`, sea green `#a2dcc2` and ice `#7bd9e9`, with two warm exceptions: the crimson of the dust `#d0567d` and the gold of the star halos `#ecca81`. The accent is rust, `#d8705c`.

## Install

```
omarchy theme install https://github.com/joseruimemory/omarchy-carina-theme
```

Two backgrounds are included: 16:10 for laptops and 16:9 for external screens.

Each one has an intro: a five-second approach through the full Roman image that settles on the still. It plays at login and when you switch to the theme. To turn intros off: `omarchy theme bg intro disable`.

## Credits

Background images and intros: cropped and animated from [Carina Nebula Complex](https://science.nasa.gov/asset/roman/carina-nebula-complex/), taken by NASA's Nancy Grace Roman Space Telescope.

Credits: NASA, STScI, Caltech/IPAC. Image processing: Joseph DePasquale (STScI), Alyssa Pagan (STScI), Robert Hurt (Caltech/IPAC), Dario Fadda (STScI), Maxime Rizzo (NASA-GSFC).

## License

The colours (`colors.toml`) are under the MIT License (see `LICENSE`). The background images and intros in `backgrounds/` are NASA imagery, used under [NASA's media usage guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/).
