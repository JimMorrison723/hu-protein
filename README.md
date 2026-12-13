> ⚠️ **Warning:** This is a vibe-coded test repository with static sample data. No live data crawling, scraping, or automated price/nutrition verification functionality exists.

# Magyar Görög Joghurt Katalógus

To view the webpage from Windows while the files are in WSL:

1. Open a WSL terminal and go to this directory:
   ```sh
   cd ~/GitHub/hu-protein
   ```
2. Start a local server (requires [Bun](https://bun.sh/)):
   ```sh
   bunx serve . -l 8000
   ```
3. On the Windows host, open **http://localhost:8000** in a browser. Leave the WSL terminal running; press `Ctrl+C` there when done.

Alternatively, with Node.js and `npx`, run this in WSL from any directory:

```sh
npx serve -p 8080 ~/GitHub/hu-protein
```

Then open **http://localhost:8080** on the Windows host. `npx` may prompt to download `serve`.

The page loads `products.csv` over HTTP, so opening `index.html` directly as a file will not load the data.

## Product data

`products.csv` is the catalog (there is no database server). The `source_url`,
`price_checked_at`, and `price_context` columns identify checked public listings.
Prices without a check date are older, unverified entries and are excluded from
the price-per-protein comparison. Older nutrition values were not rechecked;
a price check alone does not verify nutrition. Empty ingredient or nutrition fields mean the
source did not verify them; do not fill them from a different product or package.
Prices and availability can change by store, delivery address, and date. Check
the linked listing and the package label before buying or relying on allergens.
Tesco product pages blocked automated access; no complete public CBA or ALDI
product-level price/nutrition listing was verified for this update.
