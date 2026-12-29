# SGT Cricket Auction

A responsive, browser-based cricket auction desk built with React, TypeScript and Vite.

## No fake data
The app starts completely empty. It does not preload invented teams or players. Register the actual tournament teams and participants before running the auction.

## Features
- Register teams with a configurable starting purse.
- Add players with role and base price.
- Live bidding with configurable increments.
- Award players as SOLD to a selected team, with purse validation and automatic deduction.
- Mark players UNSOLD.
- Player pool, sold-player results, team purse tracker and auction activity log.
- Automatically saves data in the current browser using localStorage.
- Responsive desktop and mobile layout.

## Run locally
Requires Node.js 18 or newer.

```bash
npm install
npm run dev
```

Create a production build with `npm run build`; preview it with `npm run preview`.

## Data & deployment
Auction data is stored locally in the browser where the app is opened. It is not a multi-device live-sync system and does not have accounts or a server database. Use the same browser/device for the auction.

Deploy by importing this repository into Vercel or Netlify. Build command: `npm run build`. Output directory: `dist`.
