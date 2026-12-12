# Blackjack (C++)

Console blackjack written in C++20 with an object-oriented structure. Course project.

## Features

- Player against the dealer, with bets and a bank that is saved between sessions.
- Actions: hit, stand, double, split and pass (surrender with half the bet back).
- Deck shuffling with the Fisher–Yates algorithm.
- Statistics of played rounds: bet, result and final hand.

## Structure

| File | Contents |
|---|---|
| `Card` | a playing card and its value |
| `Deck` | a 52-card deck, shuffling and dealing |
| `Player` | hand, score, bets, bank, saving and loading player data |
| `Dealer` | dealer logic |
| `Game` | game loop, player actions, statistics |

## Build

```
cd blackjack
cmake -B build
cmake --build build
./build/blackjack
```
