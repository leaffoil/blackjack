# Blackjack Basic Strategy Advisor

A single-file Python command-line tool that recommends the basic-strategy play for a blackjack hand. It uses only the standard library.

## Usage

```
python blackjack.py [--h17] [--no-das] [--surrender]
python blackjack.py --test
```

| Flag | Meaning |
| --- | --- |
| `--h17` | Dealer hits soft 17 (default: dealer stands). |
| `--no-das` | Double after split is not allowed (default: allowed). |
| `--surrender` | Late surrender is available (default: not available). |
| `--test` | Run the built-in self-tests and exit. |

### Interactive mode

You are prompted for your hand, then for the dealer's up card.

```
Your hand: A 7
Dealer's up card: 3
Recommended action: Double
```

- Cards: `2`-`10`, `J`, `Q`, `K`, `A` (`T` also works for ten), case-insensitive.
- Separate cards with spaces or commas: `A 7`, `10,5`, `T 4 3`.
- Type `quit` at either prompt to exit.
- The dealer card is requested before your hand is checked, so an invalid hand is reported after you enter the dealer card.

## How decisions are made

1. Split, if the first two cards are a pair, splitting is allowed, and the pair chart says to split.
2. Surrender, if late surrender is on and the hand is a hard two-card hand in a surrender spot.
3. The hard or soft chart. A double that is not allowed (three or more cards, or `can_double=False`) becomes a hit (`D`) or a stand (`X`).

Surrender spots: hard 16 vs 9, 10 or Ace; hard 15 vs 10. With H17, also hard 15 and 17 vs Ace.

## Strategy data

Charts are stored as rows of dealer upcards `2 3 4 5 6 7 8 9 T A`, so each row can be compared directly with a published chart.

Cell codes: `H` hit, `S` stand, `D` double (hit if not allowed), `X` double (stand if not allowed), `P` split, `R` surrender.

- `HARD`: totals 9-16. Totals of 8 or less always hit, and 17 or more always stand.
- `SOFT`: totals 12-18. Soft 19 or more stands.
- `PAIRS_DAS` and `PAIRS_NO_DAS`: pair charts for double-after-split on and off. Fours, fives and tens are not split under no-DAS, and fives and tens are never split. Fives play as hard 10 and tens as hard 20.
- H17 differences are coded in `hard_action` (hard 11 vs Ace doubles) and `soft_action` (soft 19 vs 6 doubles, else stands).

## Python API

```python
from blackjack import Rules, basic_strategy

basic_strategy(["A", "7"], "3")                                   # "D"
basic_strategy(["9", "2"], "A", Rules(dealer_hits_soft_17=True))  # "D"
```

`basic_strategy(hand, dealer_up_card, rules=Rules(), can_double=True, can_split=True, can_surrender=True)` returns one of `"H"`, `"S"`, `"D"`, `"P"`, `"R"`. It raises `ValueError` for invalid cards, a hand of fewer than two cards, or a bust hand.

## Assumptions and known limitations

- Charts are for multi-deck games (4-8 decks).
- Under H17, soft 18 (A,7) vs a dealer 2 returns Stand. Standard H17 charts double (or stand if doubling is not allowed) there.
- `--no-das` only changes the pair chart. The function has no way to know a hand came from a split, so a post-split hand under no-DAS can still be told to double unless the caller passes `can_double=False`.
- 8,8 vs Ace is always split, even with H17 and late surrender.
- Not modelled: single/double-deck differences, doubling restrictions, one-card split aces, resplit limits, and no-peek rules.
- In interactive mode, end-of-input (Ctrl-D) and Ctrl-C raise a traceback instead of exiting cleanly.

## Tests

`python blackjack.py --test` runs 22 `assert` checks covering soft hands, splits, surrender, H17 vs S17, and no-DAS. Because they use `assert`, they do nothing under `python -O`.
