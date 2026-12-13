# historale

## Daily scores

Deploy `puzzle-scores.js` and `puzzle-scores.css` beside the updated `index.html`. Keep all existing assets. The URL of the shared score service is the script’s `data-server` attribute. Use the canonical domain or its www alias. The service rejects other origins. Gameplay, local saves and result copying remain usable offline after the page has loaded.

The standings count the first completed daily per browser. Practice stays separate. The leaderboard sums correct items from Monday through Sunday, with tied totals sharing a rank. The game’s usual reset time applies. Generated nicknames change each week. No individual guesses go to the score service.
