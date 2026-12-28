# Fusion Network website

A React landing page for the Fusion Network Minecraft community, kept as an early web-development project. The site customizes a landing-page template with the network name, introduction and community information.

This repository contains the website, not the Minecraft server or its plugins. The original page copy includes old community-size and availability claims; these have not been reverified and are not current project metrics.

## Run locally

```sh
npm install
npm start
```

`npm run build` builds the site. The project retains its original React 16 and Create React App 3 dependencies; a fresh build on a current Node version has not been verified.

## Main files

- `src/views/Home.js`: page sections
- `src/components/sections/Hero.js`: Fusion Network introduction
- `src/components/sections/FeaturesTiles.js`: community feature cards
- `src/components/sections/FeaturesSplit.js`: additional page content
- `src/components/layout/`: header and footer

## Credits and limitations

Based on [Open React Template by Cruip](https://github.com/cruip/open-react-template), as recorded in `package.json`. The reusable components, styling and template assets are third-party work. This repository shows customization of that foundation.

Unused template sections remain in the source. Analytics reads `REACT_APP_GA_CODE` from the environment; no analytics service is needed to understand the page. Old external links may no longer work.
