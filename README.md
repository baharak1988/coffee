# TUMBLE — HTML template

A coffee roaster's site told as one scroll. A scoop tips, the beans
fall into a grinder, the grounds pour into a portafilter, the machine
pulls a shot, and the cup flies down onto its saucer. Each stop has
its own room colour, a huge word behind the picture, a caption and
three figures. After the story come a subscription section and a
footer.

Plain HTML, CSS and JavaScript. There is no build step and nothing to
install.

## Run it

Upload the whole folder to any web host, or open `index.html` in a
browser. An internet connection is needed for the fonts (Google
Fonts).

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The page shell: header, the story's stage, the shop, the footer |
| `css/style.css` | Colours, type, layout |
| `js/main.js` | The content (at the top) and how the story moves (below it) |
| `js/vendor/` | GSAP and its ScrollTrigger plugin (local copies) |
| `img/` | The cut-out pictures |

## Edit it

- **Words, prices, links:** the lists at the top of `js/main.js`:
  `BRAND`, `NAV`, `HERO`, `BEATS` (the four stops: the huge word, the
  caption and the three figures), `SHOP` and `FOOTER`. Words inside
  `*stars*` are set in italic in the accent colour.
- **Room colours:** `ROOMS`, one for the opening and one for each stop.
- **Type and accent colour:** the variables at the top of
  `css/style.css`, and the font link in `index.html`.
- **How long the story is:** `.tumble { height: 620svh; }` in
  `css/style.css`. Taller is slower.

## Your own pictures

Every picture is a cut-out on a transparent background, seen from the
front and slightly above. To replace the product with your own, keep
the same set:

| File | What it shows |
| --- | --- |
| `scoop.webp`, `bean-*.webp` | Where the story starts, and what falls |
| `grinder.webp` | What the beans fall into |
| `grounds.webp` | Used very small, many times, as the pouring stream |
| `portafilter-empty.webp`, `portafilter.webp` | The same picture, empty and full |
| `machine-1/2/3/0.webp` | The same picture: cup waiting, pouring, full, cup gone |
| `cup-solo.webp`, `saucer.webp` | The cup that flies and what it lands on, in one shared frame |
| `bag.webp` | A blank bag; the roast name is printed on it by the page |

Pictures that share a row must be the same size with the object in
the same place, because the page fades between them.

If your pictures have different shapes, three sets of numbers in
`js/main.js` (under "the machinery") place things. They are in "stage
units", a hundredth of the screen's shorter side:

- the grinder's outlet: `at(1, 25.5)` in the grains section;
- the portafilter's place: `x: U(19.3)`, which puts the middle of its
  basket under the outlet;
- the flying cup's start: `CUP = { x, y, scale }`, which lays it
  exactly over the cup in the machine picture.

## Taking orders

Nothing is sent anywhere. "Start my subscription" and the newsletter
form only show a message. Both have a comment in `js/main.js` marking
where to send the data to your own system.

## Licences

GSAP and ScrollTrigger are included under GSAP's standard licence,
which is free for commercial use (see gsap.com/licensing). The fonts
are served by Google Fonts.

## The images

All the pictures were generated with an AI image tool for this
template and cut out from their backdrops. They are not photographs
of real products. Replace them with your own for production.
