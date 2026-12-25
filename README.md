# Genesis Forest

A dark, quiet, grey-green Omarchy theme: one massive tree in an ancient forest, and new life rising from its roots.

![The whole landscape](tour/1-landscape.jpg)

## The moving background

A 40-second loop without a visible seam, set at the beginning of summer:

- The trunk and the boughs stand still, as they would in a light breeze. The crown is made of 1,748 bunches of leaves, and each one sways on its own twig when the breath of wind reaches it.
- A doe touches her fawn, an owl on a bough blinks and turns its head, four pigeons cross the mist and two butterflies pass by.
- Mist, rays of light, vines, ferns, young oaks and a few falling leaves all follow the same wind.

[![Watch the film, with sound](tour/film.jpg)](https://youtu.be/MAMe514DjDc)

| | |
|---|---|
| ![The doe and her fawn](tour/2-doe-and-fawn.jpg) | ![The owl](tour/3-owl.jpg) |

## Install

```bash
omarchy theme install https://github.com/RootArtisan/omarchy-genesis-forest-theme.git
```

Before you install:

- Tested on Omarchy 4.6.1, on one laptop with a 1920×1200 screen. It holds only colors, one picture and one film, no programs.
- The download is about 36 MB, mostly the film.
- The background is a still picture (2560×1600) with a moving loop (1920×1200, 30 frames per second). Omarchy plays the loop while you are on AC power and shows the still on battery. The motion costs more power than a still picture, so you get the living forest when plugged in and the longer battery life when not.
- The loop has no sound. The film on YouTube does: wind and leaves computed from the same gusts that move the tree.

## Terminal transparency

The picture below shows terminals partly see-through. A theme cannot set this by itself. We use our own free slider for the bar, [Window transparency](https://github.com/RootArtisan/omarchy-window-transparency); the theme works without it.

![The theme in use](preview.png)

## If something goes wrong

**The colors did not change everywhere.** Run `omarchy theme set genesis-forest` again and reopen the app. Some apps read their colors only when they start.

**The background does not move.** Check that the laptop is on AC power, then pick the background again with `Super + Ctrl + Space`. If it is black: `omarchy restart shell`.

**The laptop gets warm or slow.** Keep the still picture: delete `~/.config/omarchy/themes/genesis-forest/backgrounds/loops` and set the theme again.

## Remove it

```bash
omarchy theme set everforest
omarchy theme remove genesis-forest
```

## Report a bug

[Report a bug](https://github.com/RootArtisan/omarchy-genesis-forest-theme/issues/new?template=bug.yml) with the output of `omarchy version` and a picture of the screen. Check the picture for anything personal first.

## Credits

**Background generated with AI: the picture by Nano Banana Pro (Google), the animals filmed by Kling AI, via fal.ai.** The wind, the leaves, the mist and the light are moved by our own program, and so is the sound of the film. Colors by [@root.artisan](https://www.instagram.com/root.artisan/).

Another theme of ours: [Forest in the Mist](https://github.com/RootArtisan/omarchy-forest-in-the-mist-theme).

See this theme in motion, and our other themes: [rootartisan.com](https://rootartisan.com/genesis-forest)
