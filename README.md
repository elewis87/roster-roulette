# Roster Roulette

A two-player pass-and-play draft game for phones and tablets. Each player spins for a random MLB, NFL, NBA, NCAA football or NCAA basketball team (optionally limited to one conference or division), drafts one player from it into an open lineup spot, and the app plays out the game from the players' stats.

Open the site in Safari or Chrome, then use "Add to Home Screen" to install it. The series record is saved on each device.

Player records are saved on each device. Two-device play keeps the live game in the Mathlete Firebase project (Firestore collection `rr_games`); `firestore.rules` is the full rule set to publish in the Firebase console, Mathlete's rules plus the block for this game.

Files: `index.html` is the whole game; `data.json` holds the players, stat lines and ratings.

Data: SportsDataverse (CC BY 4.0), nflverse, the Lahman Baseball Database, and Basketball-Reference and Pro-Football-Reference derived public datasets. Not affiliated with MLB, the NFL, the NBA or the NCAA.
