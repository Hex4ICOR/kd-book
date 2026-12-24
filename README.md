# KnuckleDown booking page

[book.knuckledown.app](https://book.knuckledown.app): pick your venue, a day and a time, add your
initials, then pay online or at the chair. `book.knuckledown.app/?v=<venue>` goes straight to one
venue. The venues listed are the ones with "Show on the website" ticked in Set-up on the iPad.

[book.knuckledown.app/taster](https://book.knuckledown.app/taster): book a free taster at your own
office, on a Monday or Friday.

These are copies. The pages are made and tested in [kd-hud](https://github.com/Hex4ICOR/kd-hud), as
`v.html` and `taster.html`. Change them there, then copy them here from the folder that holds both:

```
cp kd-hud/v.html kd-book/index.html
cp -R kd-hud/{taster.html,icon-180.png,look.css,book.css,venues.js,stamp.py,fonts} kd-book/
cp kd-hud/motion/{screens.css,stage.js,booking.js} kd-book/motion/
python3 kd-book/stamp.py
```

The last line stamps the pages, so that a visitor always gets the files they were tested with.

Only `sessions-config.js` and `CNAME` belong to this repository.

GitHub Pages puts whatever is on `main` live within a few minutes.
