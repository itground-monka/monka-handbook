# How a match works

*Checked against the game on 21 December 2026 · [Русская версия](ru/match-rules.md)*

A Monka match is played on a board of 40 cells. Players roll two dice, buy companies, collect rent, trade with each other and bid at auctions. Money inside a match exists only in that match: it is not the account's MCoin.

## Turn

1. Roll two six-sided dice and move your token. The first player is drawn by lot.
2. A double gives you another roll. A third double in a row sends you to jail.
3. Resolve the cell you land on (see below). During your turn you can also upgrade, mortgage and offer trades.

<p align="center"><img src="images/turn-en.webp" width="400" alt="Before the first roll in Monka: both pawns on Start and the Roll the dice button"></p>

```mermaid
flowchart TD
    A[Roll two dice] --> B[Move your pawn]
    B --> C{Where did you land?}
    C -->|Unowned company| D[Buy it or send it to auction]
    C -->|Someone else's company| E[Pay rent to the owner]
    C -->|Chance| F[Draw a card]
    C -->|Tax| G[Pay the tax]
    C -->|Police| H[Go to jail]
    D --> I{Rolled a double?}
    E --> I
    F --> I
    G --> I
    I -->|Yes, 1st or 2nd| A
    I -->|No| J[Upgrade, mortgage, offer trades, end turn]
```

Every roll comes from a random seed of the match; items and VIP do not change the dice.

## Cells

| Cell | What happens |
|---|---|
| Unowned company | Buy it at its price or send it to auction |
| Someone else's company | Pay rent to the owner |
| Your own company | Nothing |
| Spawn point (cell 1) | +2,000 each time you pass it, +1,000 more if you land on it exactly |
| Chance (6 cells) | Draw a card from a deck of 20 |
| Income tax (cell 5) | Pay 2,000, or 10% of your cash if you have more than 20,000 |
| Wealth tax (cell 37) | Pay 1,000 |
| Jail by the beach (cell 11) | Just visiting, unless you were sent there |
| Police (cell 31) | Go to jail |
| Park (cell 21) | Nothing happens |

The full board with prices and rents is in [The board](board.md).

**Chance cards:** money wins and losses, a Birthday (every opponent pays you 500), Insurance, Repairs, Portal, Go to jail, Skip turn and Reverse move.

**Jail:** pay 500 or try to roll a double. After three failed attempts you must pay. While in jail you can still trade and upgrade.

## Buying and auctions

When you land on an unowned company you may buy it or send it to auction.

<p align="center"><img src="images/ownership-en.webp" width="400" alt="Buying an unowned company in Monka: the Buy button after landing on a cell"></p>
<p align="center"><img src="images/auction-en.webp" width="400" alt="An auction in Monka: a company goes under the hammer, the next player can bid 1,800 or pass"></p>

- The player who sends a company to auction **cannot bid** on it.
- The opening bid is the company's price; each next bid adds 100.
- Each bidder has 20 seconds. Players bid in turn or pass. If a player cannot afford the next bid, the game records a pass.
- If everyone passes before the first bid, the company stays unowned.
- During an auction nobody can offer a trade or mortgage a company to raise cash.

Full guide: [Property auctions](https://monka.space/articles/auctions/)

## Rent, niches and stars

Companies belong to **niches**: Perfumery, Fashion, Web services, Beverages, Airlines, Restaurants, Hotels and Startups, plus Vehicles and Developers.

<p align="center"><img src="images/company-card-en.webp" width="400" alt="Company card in Monka: the Perfumery niche, rents with and without stars"></p>
<p align="center"><img src="images/upgrade-en.webp" width="400" alt="Upgrading a company in Monka: rents for one to four stars and Gold, upgrade price and mortgage value"></p>

- Owning **every company of an ordinary niche** lets you improve its companies with stars: 1★ to 4★, then Gold (level 5). Rent grows with each level.
- One upgrade per niche per turn. In Casual, upgrades inside a niche must be built evenly.
- Selling an upgrade back returns its full price.
- **Vehicles** (4 cells) charge 250 / 500 / 1,000 / 2,000 depending on how many unmortgaged Vehicles the owner has.
- **Developers** (2 cells) charge the dice total × 100 with one owned, × 250 with both.
- A mortgaged company charges no rent.

## Mortgage

- You can mortgage a company that has no upgrades and receive its mortgage payout.
- To get it back you pay the redeem cost (payout +20%). Amounts are in [`data/board.csv`](../data/board.csv).
- A mortgage must be redeemed within 15 rounds (7 at quick pace). Otherwise the company returns to the bank and becomes unowned.

<p align="center"><img src="images/mortgage-en.webp" width="400" alt="Mortgaging a company in Monka: payout, redeem cost and rent levels"></p>

## Trades between players

Offers are checked by the game before the other player sees them. A company is valued at its purchase price, or half of it if mortgaged.

<p align="center"><img src="images/trade-en.webp" width="400" alt="Trade offer in Monka: two companies offered for one company plus cash, with balances after the deal"></p>

| Offer | Allowed when |
|---|---|
| Money for money | Only between teammates in 2v2 |
| Money for companies | The money is at least the value of the companies, and one side is worth no more than twice the other |
| Companies for companies | Each side is worth at least 1,000, and one side is worth no more than twice the other |
| Any offer between 2v2 teammates | Always: no value limits |

- Up to three offers per round. The other player has 15 seconds to answer.
- Companies of a niche that already has upgrades cannot be traded.
- No trades while an auction is running.

The checks are also in [`data/trade-rules.json`](../data/trade-rules.json). Full guide with a worked example: [Property trading](https://monka.space/articles/property-trading/)

## Loan

From round 16 (round 8 at quick pace) a player can take one loan of 5,000 and must repay 5,500 within 15 rounds. In Casual and Fast the loan needs VIP; in Competitive it is open to everyone.

<p align="center"><img src="images/payment-en.webp" width="400" alt="Paying rent in Monka when cash is short: mortgage companies or take a bank loan"></p>

## Timers

| Action | Time | With VIP |
|---|---|---|
| Before the roll | 60 s | 150 s |
| Buy or auction | 60 s | 100 s |
| Pay | 35 s | 70 s |
| Jail decision | 25 s | 50 s |
| Bus or triple choice | 20 s | 40 s |
| Auction bid | 20 s | 20 s |

If a timer runs out, the player is eliminated. A room created **without timers** has no such limit.

## Bankruptcy and the end of the match

- A player who cannot pay sells upgrades and mortgages companies automatically. The creditor receives what can be paid; the player is eliminated, and their companies become unowned.
- In 2v2 a bankruptcy or a surrender eliminates the whole team.
- The last player (or team) left wins.

### Late game

There is no fixed time limit, but the economy closes long matches:

| | Normal pace (Casual) | Quick pace (Fast, Competitive) |
|---|---|---|
| Passing the Spawn point stops paying | after 40 min | after 30 min |
| 50% of each rent goes to the bank | after 50 min | after 40 min |
| 75% | after 60 min | after 50 min |
| 90% | after 70 min | after 60 min |
| 99% | after 80 min | after 70 min |

Full guide: [How to avoid bankruptcy](https://monka.space/articles/avoid-bankruptcy/)

---

Play: [start a match on monka.space](https://monka.space/?utm_source=github&utm_medium=referral&utm_campaign=monka_handbook&utm_content=rules) · Official rules page: [monka.space/rules](https://monka.space/rules/)
