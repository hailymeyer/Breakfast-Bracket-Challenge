# Breakfast Bracket Challenge

Pit eight breakfast cravings against each other in a bracket, crown a champion, and get the three nearby independent breakfast spots that best match how you played.

The whole app is one file, `index.html`, with no server and no build step.

## Try it

Open `index.html` in a browser. With no API key it runs in **demo mode** on sample restaurants placed around your location. If location is blocked, demo mode offers a sample location.

## How it works

1. **Welcome**: logo and Get Started.
2. **Distance**: choose 1 to 25 miles; the browser asks for your location, and the restaurant search starts in the background.
3. **Bracket**: 8 features, single elimination. Tap the one that matters more. Undo fixes a mis-tap; Reseed shuffles into new first-round matchups.
4. **Results**: the top 3 spots with Google stars, distance, price, a "See on Yelp" link and a 100-word "why we picked it" review.

Scoring: champion 8 points, runner-up 5, semifinal losers 3, quarterfinal losers 1 (23 total). Each restaurant gets a 0 to 1 score per feature, and its match is `100 × Σ weight × score`. Places under 3.5 stars or 15 reviews, chains on the blocklist, and names that appear twice in one search are left out.

Everything you might want to change (features, seeding, points, chain blocklist, quality floor) lives in the settings block at the top of the `<script>` in `index.html`.

## Using real restaurants (Google Places)

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project and turn on billing (Google requires a card even for the free tier).
2. Enable **Maps JavaScript API** and **Places API (New)**.
3. Create an API key under *APIs & Services → Credentials*, then restrict it:
   - **Application restriction**: Websites, with your site's address (for example `https://YOUR-NAME.github.io/*`).
   - **API restriction**: only the two APIs above.
4. Optionally set a daily quota cap on Places API (New) so a bill can't surprise you. Each game uses 1 or 2 searches.
5. Add the key either by pasting it into `GOOGLE_MAPS_API_KEY` at the top of the script, or by clicking **Google key settings** on the welcome screen (saved in that browser only).

Browser keys are visible to anyone who views the page source, which is why the restrictions in step 3 matter.

## Hosting on GitHub Pages

Location needs https, and key restrictions need a real web address, so GitHub Pages is a good home:

1. In the repository, go to *Settings → Pages*.
2. Under *Build and deployment*, choose *Deploy from a branch*, pick the branch and `/ (root)`, and save.
3. The app appears at `https://<user>.github.io/Breakfast-Bracket-Challenge/`. Add that address to your key's website restrictions.
