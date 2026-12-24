# KnuckleDown booking page

[book.knuckledown.app](https://book.knuckledown.app): pick a day and a time, add your initials,
then pay online or at the chair. Another venue is `book.knuckledown.app/?v=<venue>`.

This is a copy. The page is made and tested in [kd-hud](https://github.com/Hex4ICOR/kd-hud), where
it is `v.html`. Change it there, then copy it here from the folder that holds both:

```
cp kd-hud/v.html kd-book/index.html
cp kd-hud/icon-180.png kd-book/
cp kd-hud/motion/{screens.css,stage.js,booking.js} kd-book/motion/
```

Only `sessions-config.js` and `CNAME` belong to this repository. The config names the venue to show
when the link has none.

GitHub Pages puts whatever is on `main` live within a few minutes.
