# Customization Guide

The site is one page, `index.html`, styled by `css/styles.css`. There is no JavaScript and no build step.

## Change an app's text or link
Find its section in `index.html` (`id="gradevine"`, `id="marinate"` or `id="neonfury"`) and edit the words or the App Store link. The two smaller apps are in the section with the class `small-apps`.

## Swap a screenshot
Replace the file in `img/` and keep its name. If the new picture has a different shape, update the `width` and `height` on its `<img>` tag.

## Add a photo and a short bio
Both spots are marked with comments in the `id="about"` section of `index.html`.

## Change a color
The app colors are at the top of `css/styles.css`, under `:root`.

## Publish
Whatever is on the `main` branch is the live site (see `CNAME`).
