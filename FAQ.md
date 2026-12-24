# FAQ

### Are the flats real?

No. The building, its address, flats, prices and states are invented. There is no seller and no agent, so nothing can be bought, rented or booked.

### Where do the prices come from?

From a simple rule in `src/lib/building.ts`: a price for a metre that depends on the floor, side, corner and type. It describes no market. See [[Building Data|Building-Data]].

### Does the mortgage calculator show offers of banks?

No. The visitor types the rate. The value at the start is an example, and the page says so. Commission, insurance and changes of the rate are not counted.

### Are the costs of buying real?

They follow Polish acts and regulations checked on 24 December 2026, and the guide links to them. This is general information, not legal advice. When the law changes, update `src/lib/loan.ts` together with `costs.md` in both languages in [`src/content/guides`](https://github.com/dawidolko/Rent-App-Vue/tree/main/src/content/guides).

### Do I need Chrome to build the site?

No. Since version 2.0.0 the pages are drawn by Vue in Node.js. A local Chrome is needed only for `npm run test:browser` and `npm run images`.

### Which Node version should I use?

22.18 or newer, as `engines` in `package.json` says. The tests are TypeScript files that Node.js runs directly. The workflow uses Node.js 24.

### Which port does the dev server use?

5173. `npm run preview` uses 4173, or the port in the variable `PORT`.

### Does `npm run lint` change my files?

No. It only reports faults.

### Where are saved flats kept?

In the local storage of the browser (`rentapp.saved`, `rentapp.compared`, `rentapp.theme`). They are not sent anywhere. A comparison can be shared by its address.

### Why are single flats missing from search engines?

They are marked `noindex` on purpose, because invented flats should not appear as offers.

### Can I load external images or scripts?

Not without changing the policy in `scripts/prerender.mjs`. The Content-Security-Policy allows scripts, fonts and connections only from the site itself, and images also from `data:` addresses.

### Where do I change texts, titles and descriptions?

Texts are in `src/content/en.ts` and `src/content/pl.ts`, and both languages need the same parts. Titles and descriptions of the pages are in `src/server/index.ts`, those of the guides in `src/content/guides.ts`.
