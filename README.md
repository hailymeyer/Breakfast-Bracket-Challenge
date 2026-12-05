# Breakfast Bracket Challenge

A single-page app (`index.html`) that helps you pick a breakfast spot. Instead of ranking restaurants, you run a bracket of eight things you care about at breakfast. The bracket sets how much each one counts, and the app recommends the top three independent (non-chain) breakfast spots near you.

## How it works

1. **Welcome**: tap Get Started.
2. **Distance**: choose 1 to 25 miles and allow location access.
3. **Bracket**: pick a winner in each of 7 matchups. Undo fixes a mis-tap, and Reseed shuffles the first-round matchups.
4. **Results**: the top 3 spots, each with its name linked to its website, its Google star rating, a Yelp link and a 100-word explanation of why it was picked.

The eight features are Great Coffee Drinks, Healthy and Fresh, Hearty Classic Plates, Boozy Brunch, Sweet Treats, Quick and Close, Cozy Vibes and Patio, and Local Legend. Weighting by finish: champion 8 points, runner-up 5, semifinalists 3 each, quarterfinalists 1 each. Each feature's weight is its points divided by 23.

## Demo mode vs live restaurants

With no API key, the app uses built-in sample restaurants, so you can try it right away.

For real restaurants near you, you need a **Google Maps API key**:

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable billing. A card is required, but 1,000 Nearby Searches a month are free, and one game uses 1 or 2.
2. Enable **Maps JavaScript API** and **Places API (New)**.
3. Create an API key. Under *Application restrictions*, choose **Websites** and add your site's address (for example `https://<user>.github.io/*`). Under *API restrictions*, allow only the two APIs above.
4. Optional: set a daily quota cap on Places API (New) to avoid surprise charges.
5. Paste the key into `GOOGLE_MAPS_API_KEY` at the top of the script in `index.html`. You can also paste it in the app under *Restaurant data* on the distance screen, which saves it in that browser only.

Anyone can see a key that's placed in a web page, so the website and API restrictions are what keep it safe.

## Chains

Large chains are excluded in two ways: a name blocklist (`CHAIN_BLOCKLIST` at the top of the script), and a rule that drops any name appearing at two or more locations in the same search.

## Hosting

Location access needs `https`, so host the file on GitHub Pages or any static host. It also opens directly from your computer for testing.
