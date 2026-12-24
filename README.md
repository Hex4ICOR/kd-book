# KnuckleDown booking page

[book.knuckledown.app](https://book.knuckledown.app): pick your venue, a day and a time, add your
initials, then pay online or at the chair. `book.knuckledown.app/?v=<venue>` goes straight to one
venue. The venues listed are the ones with "Show on the website" ticked in Set-up on the iPad.

This is a copy. The page is made and tested in [kd-hud](https://github.com/Hex4ICOR/kd-hud), where
it is `v.html`. Change it there, then copy it here from the folder that holds both:

```
cp kd-hud/v.html kd-book/index.html
cp -R kd-hud/{icon-180.png,look.css,venues.js,fonts} kd-book/
cp kd-hud/motion/{screens.css,stage.js,booking.js} kd-book/motion/
```

Only `sessions-config.js` and `CNAME` belong to this repository.

GitHub Pages puts whatever is on `main` live within a few minutes.
