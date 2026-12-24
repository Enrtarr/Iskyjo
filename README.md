# Iskyjo

A single-player card game built in Java with JavaFX, mainly inspired by Skyjo and Balatro. The goal each round is to score enough points with your deck, using jokers you collect from a shop between rounds.

> **This project is discontinued.** The core gameplay loop works, but no new features or fixes are planned. The code stays available as is.

## About this project

Iskyjo was my first full-blown project. I wrote the current version of the code on my own in about three weeks, with assets made by [maaple](https://github.com/maapleuh). The code isn't perfect, and some parts are unfinished (see [Known limitations](#known-limitations)).

## How it works

Each round, cards are dealt face-down into a personal grid. On your turn you take the top card of the draw pile, then choose to replace one of your cards with it, or to throw it away and flip one of your hidden cards. Drawing from the discard pile is intentionally not possible in single-player. The round ends once all your cards are revealed. Full columns of matching values are cleared automatically.

At the end of a round, all remaining card values are summed, combos (matching streaks across rows, columns and diagonals) are scored, and your jokers apply their bonuses on top. If the combined score reaches the round quota you move on to the shop, otherwise the game ends.

## Project structure

```
iskyjo/src/main/java/com/neuilleprime/
  Main.java                  - usage instruction display
  game/                      - core game logic (cards, deck, piles, players, controller)
    actions/                 - command pattern for all player actions
    events/                  - event types dispatched by GameController
  jokers/                    - joker base class and all joker implementations
  gui/
    main/                    - JavaFX entry point (MainGui)
    components/              - reusable UI components (CardView, DeckView, JokerView, ...)
    screens/                 - one class per screen (Menu, Game, Result, Shop, ...)
    utils/                   - shared helpers (AssetLoader, ScreenManager, SideBarsHelper)
```

## Getting started

**Requirements:** Java 21+, Maven, JavaFX 21

```bash
cd iskyjo
mvn javafx:run
```

## Jokers

Jokers are passive items bought in the shop between rounds. They come in five rarities (Common, Uncommon, Rare, Epic, Legendary) and belong to one of three categories:

- **DECK** - applied to every card in your grid before scoring
- **COMBO** - applied to detected streaks during scoring
- **CARD** - meant for a single card (not functional, see [Known limitations](#known-limitations))

Current jokers:

| Name | Rarity | Effect |
|---|---|---|
| Add X Card | Common | Adds X to one card's value |
| Add X Deck | Rare | Adds X to every card in the deck |
| Combo Left | Common | Adds X to the streak multiplier of combos of a given size |
| Combo Right | Common | Adds X to the card value of combos matching a given value |
| Combo Left All | Uncommon | Adds X to the streak multiplier of all combos |

## Known limitations

These are known and won't be fixed:

- **Add X Card** can be bought, but its effect is never applied.
- **Combo Left** and **Combo Right** change the score shown in the result animation, but not the actual score.
- **Add X Deck** is labelled Rare, but appears in the shop as often as a Common joker.
- The shop shows a joker's base price, but buying it costs twice that amount.
- Only about half of the discard pile goes back into the draw pile between rounds.
- The game is expected to crash at the end of round 15, because only 15 round scores are defined.
- Multiplayer and the leaderboard were never finished.

## Preview

<table align="center">
  <tr>
    <td align="center"><img src="iskyjo/src/main/resources/Assets/Preview/preview1.png"/></td>
    <td align="center"><img src="iskyjo/src/main/resources/Assets/Preview/preview2.png"/></td>
    <td align="center"><img src="iskyjo/src/main/resources/Assets/Preview/preview3.png"/></td>
  </tr>
</table>

## AI usage

AI was used to write the Javadoc comments and documentation, including this README. The game code was written by hand, except for `Joker.getRandomType()`, which was AI-generated. No AI was used to create the assets.

## Credits

- Code by [Enrtarr](https://github.com/Enrtarr)
- Assets by [maaple](https://github.com/maapleuh)
