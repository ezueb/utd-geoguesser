# UTD GeoGuesser

A guessing game about the UT Dallas campus. You see a photo taken somewhere on campus, drop a pin where you think it was, and the closer you are, the more you score.

In summer 2026, 20 incoming freshmen used it to learn their way around campus.

![A round of UTD GeoGuesser: a photo of the Plinth on the left, the campus map on the right with the guess and the real spot joined by a line, 220 feet apart, worth 4,108 points](images/round.webp)

## How it works

- **Pick a difficulty.** Easy, medium or hard, from 15 campus locations. Each game is 5 rounds.
- **Guess.** Drop a pin on the campus map.
- **Score.** Points depend on how far your pin is from the real spot.
- **Leaderboard.** Sign in to save your scores and see where you rank.

## What I built

A team project with classmates. I made the most commits and built the backend:

- Sign-up and sign-in, with passwords kept safe and logins checked with JWT tokens
- Pages that only signed-in players can open
- Saving scores and the real leaderboard
- The campus locations with correct coordinates, and choosing rounds by difficulty

Later I also redesigned the game screen in the picture: round progress, a big points result, how far off you were, and the place named once you guess.

## Built with

React · Vite · Node.js · Express · MongoDB · JWT

## Code

The code is private. I'm happy to walk through it or share access with recruiters on request. You can reach me through my [GitHub profile](https://github.com/ezueb).

---

© 2026 D'Adrean Calderon. All rights reserved. No part of this project may be copied or reused without written permission.
