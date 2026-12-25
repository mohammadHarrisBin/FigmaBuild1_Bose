# Bose Landing Page

![Bose landing page banner](docs/banner.png)

A React landing page built from a Figma community design. It recreates the Bose QuietComfort 35 II product page: dark hero with floating headphones, a colour picker that swaps the black and silver models, a "coming soon" state for the other colours and a buy block.

Live: https://mohammadharrisbin.github.io/FigmaBuild1_Bose/ (older copy: https://figmabuild1-bose.pages.dev/)

## Screenshots

![Hero](docs/screenshots/01-home.jpg)

![BUY NOW feedback](docs/screenshots/02-buy.jpg)

![Colour picker with a coming soon colour](docs/screenshots/03-colors.jpg)

## What changed

- `BUY NOW` now responds. Silver shows "added to your bag" with a note that checkout is a design demo; the coming-soon colours explain that silver is the one you can pick today.
- The page title is set to "Bose QuietComfort 35 II · Landing page" with a meta description. It used to be the default "React App".
- Pick a colour to see the selected ring and the label; the silver swatch shows the headphones, the others show the "COMING SOON" artwork.

## Run locally

```bash
npm install
npm start
```

Open http://localhost:3000. `npm run build` makes a production build in `build/`.

## Stack

React 18, Create React App, plain CSS. Hosted on Cloudflare Pages.

## License

MIT
