# Es Teler Malang Berkah

A one-page static website for Es Teler Malang Berkah, a local dessert drink stall in Malang, East Java, Indonesia. The page presents the stall, its menu, an online ordering link, and an embedded location map.

## Features

- Responsive single-page layout for desktop and mobile
- Menu section with the stall's signature drinks
- Direct ordering link to the stall's GoFood listing
- Embedded Google Maps location with lazy loading
- Click-to-call phone number in the footer
- No JavaScript, no build step, and no external assets besides the map embed and ordering link

## Tech stack

- HTML5
- CSS3 (flex-free, card-based layout with a mobile media query)
- Google Maps embed and a GoFood ordering link

## Run locally

Clone the repository, then serve the folder with any static file server:

```bash
git clone https://github.com/ikipardi/estelermalang.github.io.git
cd estelermalang.github.io
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Opening `index.html` directly also works.

## Project structure

```text
index.html   Page content: about, menu, ordering, and location
style.css    Layout, cards, and responsive rules
```

## License

MIT. See [LICENSE](LICENSE). The business name, menu, address, and phone number belong to the stall.
