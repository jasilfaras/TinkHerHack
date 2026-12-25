# TinkHerHack 5.0

The website for the fifth edition of TinkerHub's hackathon for women, this February across Kerala.

One HTML file and one stylesheet. No JavaScript, no build step.

## Run it

```sh
python3 -m http.server 8055
```

Open http://localhost:8055. Opening `index.html` directly hides the logo, stars and buttons, because browsers block CSS masks on `file://`.

## Files

- `index.html`: all the content
- `site.css`: colours, type, layout and the scroll effects
- `img/`: brand kit artwork and event photos
- `fonts/`: the headline font

## Design

Every section is a poster in one brand kit colour: magenta gates, black lace, green vines, pink hat, red TinkerHub, lime questions. Use only kit artwork and real event photos.

- Colours: lime `#AAFF04`, ink `#1A1A1A`, magenta `#FF00D8`, pink `#FF7EA4`, green `#02A76D`, red `#C51F1C`
- White or lime text on magenta: 24px and up, or 19px bold
- The scroll effects are CSS only. With reduced motion, or in browsers without scroll timelines, the page is still.

## Before launch

- Replace `fonts/thh-script-draft.woff2` with the licensed font. The draft is missing `j p q v x z` and `?`.
- Confirm the dates, numbers, volunteer roles and who can take part.
- Confirm permission to use the event photos.
- Replace the email links with forms.
