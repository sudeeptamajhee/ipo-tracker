# India IPO Tracker

A lightweight client-side tracker for Indian IPOs (Open, Upcoming, and Recently Listed) with verified data samples sourced from ipomarket.in, NSE and BSE.

This repository contains a single-page HTML app (index.html) that displays IPO price bands, lot sizes, minimum investment, grey market premium (GMP), estimated listing values, subscription levels and quick recommendations.

## Features

- View Open, Upcoming and Recently Listed IPOs with separate tabs.
- Filter by Mainboard / SME or show all.
- Per-IPO cards with price bands, lot sizes, minimum investment, GMP and recommendation badges.
- Summary stats (counts, average GMP) and a simple live ticker header.
- Offline-friendly single-file app using plain HTML, CSS and vanilla JavaScript.
- Data included in the file for verification / demo (VERIFIED constant in index.html).

## Data & Disclaimer

- Data shown in this demo is sourced from ipomarket.in and public exchange data (NSE / BSE) and is included as example/verified snapshots inside `index.html`.
- Important: GMP (Grey Market Premium) is unofficial, unregulated grey market data — it is not endorsed by SEBI, NSE, or BSE. Use at your own risk. See the in-app disclaimer.

## Usage

To open the tracker locally:

1. Clone the repo:

   git clone https://github.com/sudeeptamajhee/ipo-tracker.git
2. Open `index.html` in your browser, or serve it with a simple static server:

   python -m http.server 8000
   # then open http://localhost:8000

3. Use the Refresh button to re-render the included data and switch filters/tabs.

## Development

- The app is a single file: `index.html` (contains CSS and JS). The main dataset used for the demo is the `VERIFIED` object defined near the top of the script.
- To update data, edit the `VERIFIED` object in `index.html` or wire it to an external data source.

## Tech

- Plain HTML, CSS and vanilla JavaScript
- Google Fonts: Inter and JetBrains Mono

## Contributing

Contributions are welcome. Open an issue or submit a pull request for fixes, data improvements, or feature suggestions.

## License

MIT — see LICENSE for details.

---

Data snapshot in this repo is for demonstration purposes only. For live/official IPO data, consult the official exchange websites and regulatory filings.