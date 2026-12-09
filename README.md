# Markie Investments Limited

Static website (no build step). Rental listings with filters, saved homes and viewing requests.

## Deploy to Vercel
1. Open a terminal in this folder.
2. Run `npx vercel --prod` and answer the prompts (framework: Other, no build command, output directory `.`).

Or push this folder to a GitHub repository and import it at vercel.com/new.

## Edit listings
Listings are in the `P` array near the bottom of `index.html`. Photos live in `images/` and are matched by listing id in the `IMG` object.

The viewing form and contact details are placeholders and need real ones before launch.
