# Kopag

Kopag helps you find a coffee shop in Surabaya, Malang, Jakarta or Bandung. The list comes from OpenStreetMap, so there is no database to maintain.

**Live demo:** [coffe-shop-tracker.vercel.app](https://coffe-shop-tracker.vercel.app)

![Kopag home page with the headline "Cari Kopi Pagi Terdekat di Kotamu"](docs/preview.jpg)

## How it works

1. You pick a city.
2. The app asks the Overpass API for named cafés in that city's area.
3. Cafés with more details, such as wifi, outdoor seating, opening hours and an address, are listed first. The page shows the top 20.

OpenStreetMap does not have complete details for every café, so check the opening hours before you go.

## Built with

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS.

## Run it locally

```bash
npm install
npm run dev
```

Then open `http://localhost:3000`. No API key is needed. Set `OVERPASS_URL` only if you want to use another Overpass server.
