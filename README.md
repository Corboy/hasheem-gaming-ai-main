# HASHEEM GAMING

HASHEEM GAMING is a Vite and React storefront for browsing PC, mobile, and PlayStation games. Products have detail pages; visitors can try cart and wishlist flows, and the admin views demonstrate managing the game catalogue, orders, and support.

## Run locally

Use Node.js 22 and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:8080. Browse from `/` into a game page, then try adding a game to the cart. The login and admin routes are for local UI review. Basket, wishlist, and demo session state use browser storage. This checkout should not be used as a production payment or admin authorization system without a verified server-side backend; do not put secrets in `VITE_*` variables.

## Code map

- `src/pages/` defines the storefront, game detail, login and support routes. `src/pages/admin/` contains catalogue and dashboard screens.
- `src/contexts/` holds the catalogue, commerce, orders and session state. `src/data/` contains the starting catalogue and site settings.
- `src/assets/` contains game artwork; `public/` holds the site icon and discovery assets.

## Checks

```sh
npm run lint
npm test
npm run build
npm run preview
```

The build writes to `dist/`. A static host should route client-side paths to `index.html`. After a change, verify catalogue navigation, the game details, and the cart at mobile and desktop widths.
