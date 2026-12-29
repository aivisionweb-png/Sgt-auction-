# SGT Cricket Auction Software

A responsive cricket auction management desk built with React, TypeScript and Vite.

## No fake data
The workspace starts empty. Add the actual teams and participants for your tournament. There are no sample players or preloaded teams.

## Separate management modules
- **Tournament dashboard:** at-a-glance overview, quick access, player pipeline and recent activity.
- **Auction room:** random draw, live bidding, SOLD/UNSOLD controls.
- **Player studio:** individual registration and bulk import.
- **Team manager:** starting purse, remaining balance and squad count.
- **Results centre:** sold/unsold register, squad summary, activity log and CSV export.

## Auction workflow
1. Register teams and their starting purses.
2. Add players individually or bulk-import lines in `Name,Role,Base Price` format.
3. Use **Random Player Draw** to select one available player without repeating players already sold or marked unsold.
4. Raise bids using the chosen increment.
5. Select the winning team and mark SOLD. The team's purse is checked and deducted automatically.
6. Mark UNSOLD and optionally return an unsold player to the auction later.
7. Review team purse standings, sold squads, unsold players and auction activity. Export results to CSV.

## Run
Requires Node.js 18+.

```bash
npm install
npm run dev
```

Production build: `npm run build`; preview: `npm run preview`.

## Storage and limitations
Data is saved in localStorage in the browser/device used to operate the auction. This version is a single-device control desk: it does not provide multi-device real-time synchronization, user accounts, or a cloud database. Keep the auction on the same browser/device and export CSV backups regularly.

## Deploy
Import the repository into Vercel or Netlify. Build command: `npm run build`. Output directory: `dist`.
