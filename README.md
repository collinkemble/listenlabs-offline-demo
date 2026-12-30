# Listen Labs Offline Demo (NTO Corvara launch)

A click-through demo of Listen Labs Twins (AI research twins), rebuilt as real HTML/CSS in the Listen Labs platform look. The study tests the launch promotion for NTO's new Corvara running shoes.

- `index.html`: hosted version (Heroku serves it at the app root).
- `offline/listenlabs-demo-offline.html`: single self-contained file. Double-click it to run with no internet connection.

## Presenting
Use → to advance and ← to step back. You can mix clicks and arrow keys. → on the last step starts over; clicking the Listen Labs mark returns to step 1. The demo always opens on the empty Twins screen (nothing is saved between sessions).

| # | Step |
|---|------|
| 1 | Chat tab: "What can I help you discover? Ask your Twins" |
| 2 | Click the box and press any key: the Corvara launch-offer question types itself (press again to finish instantly) |
| 3 | Send: 300 NTO runner twins answer; dot chart fills in, Option A (15% off launch week) wins 61%, share table and reasons |
| 4 | Click a dot: twin profile (Jordan R., 34, marathon trainer) |
| 5 | Click the box and press any key: follow-up asking twins to rank three Corvara launch email subject lines |
| 6 | Send: subject line ranking (Meet Corvara: your fastest miles start here leads with 48%) |
| 7 | Details tab: Study Report Details (presentations, emotional analysis, participant screening) |

URLs: the Chat tab is the root; `#details` opens the Details tab.

## Hosting (Heroku)
The repo includes a tiny Node server with no dependencies (`server.js`, `package.json`, `Procfile`), so Heroku detects it as a Node.js app and serves `index.html` at the app's root URL.
