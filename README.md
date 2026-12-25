# Blackjack Trainer

**Play it here: https://arthur-dussaix.github.io/blackjack-trainer/**

A blackjack trainer that grades every decision so you can learn to play perfectly.

## Features

- **Real shoe.** 6 decks by default (1, 2 or 8 in settings). Dealt cards stay out until the cut card comes out at 75% penetration and the shoe is reshuffled.
- **Perfect basic strategy.** Every hit, stand, double, split and surrender is checked. When you are wrong, it tells you the right play and why.
- **Hi-Lo count.** Running count and true count, which you can hide. When hidden, check your own count at any time.
- **Count deviations.** The Illustrious 18 and the Fab 4 surrenders, plus insurance at TC ≥ +3.
- **Bet spread.** Bets of 1, 2, 4, 6 or 8 units are graded against the true count.
- **$1,000 bankroll** and stats: accuracy by decision type, bankroll chart and recent mistakes.

## Rules

Dealer stands on soft 17 (H17 optional), dealer peeks for blackjack, double on any two cards, double after split, split up to 4 hands, split aces get one card, late surrender, blackjack pays 3:2.

## Run it

It's a single `index.html` file. Open it in a browser, or serve the folder with any static server. Progress is saved in your browser.

## License

MIT. See `LICENSE`.
