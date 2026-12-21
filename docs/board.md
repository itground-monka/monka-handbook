# The board

*Checked against the game on 21 December 2026 · [Русская версия](ru/board.md)*

<p align="center"><img src="images/board-en.webp" width="400" alt="The full 40-cell Monka board in the middle of a four-player match, with owners and rents"></p>

The Monka board has 40 cells: 22 ordinary companies in 8 niches, 4 Vehicles, 2 Developers, 6 Chance cells, 2 taxes and 4 corners. The same board is used in every mode. The data is in [`data/board.csv`](../data/board.csv).

## Niches

| Niche | Cells | Price range |
|---|---|---|
| Perfumery | 2, 4 | 600 |
| Fashion | 7, 9, 10 | 1,000–1,200 |
| Web services | 12, 14, 15 | 1,400–1,600 |
| Beverages | 17, 19, 20 | 1,800–2,000 |
| Airlines | 22, 24, 25 | 2,200–2,400 |
| Restaurants | 27, 28, 30 | 2,600–2,800 |
| Hotels | 32, 33, 35 | 3,000–3,200 |
| Startups | 38, 40 | 3,500–4,000 |
| Vehicles | 6, 16, 26, 36 | 2,000 |
| Developers | 13, 29 | 1,500 |

## All cells

Rent 0 is the rent without upgrades; 1★–4★ and Gold are the upgrade levels, available once you own the whole niche. Upgrade is the price of one level. Mortgage is what you receive; Redeem is what you pay to get the company back.

| Cell | Name | Price | Rent 0 | 1★ | 2★ | 3★ | 4★ | Gold | Upgrade | Mortgage | Redeem |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Spawn point |  |  |  |  |  |  |  |  |  |  |
| 2 | Perfumery 1 | 600 | 20 | 100 | 300 | 900 | 1,600 | 2,500 | 500 | 500 | 600 |
| 3 | Chance |  |  |  |  |  |  |  |  |  |  |
| 4 | Perfumery 2 | 600 | 40 | 200 | 600 | 1,800 | 3,200 | 4,500 | 500 | 500 | 600 |
| 5 | Income tax |  |  |  |  |  |  |  |  |  |  |
| 6 | Vehicles 1 | 2,000 | 250–2,000 * |  |  |  |  |  |  | 1,000 | 1,200 |
| 7 | Fashion 1 | 1,000 | 60 | 300 | 900 | 2,700 | 4,000 | 5,500 | 500 | 500 | 600 |
| 8 | Chance |  |  |  |  |  |  |  |  |  |  |
| 9 | Fashion 2 | 1,000 | 60 | 300 | 900 | 2,700 | 4,000 | 5,500 | 500 | 500 | 600 |
| 10 | Fashion 3 | 1,200 | 80 | 400 | 1,000 | 3,000 | 4,500 | 6,000 | 500 | 500 | 600 |
| 11 | Jail by the beach |  |  |  |  |  |  |  |  |  |  |
| 12 | Web services 1 | 1,400 | 100 | 500 | 1,500 | 4,500 | 6,250 | 7,500 | 750 | 750 | 900 |
| 13 | Developers 1 | 1,500 | ×100 / ×250 ** |  |  |  |  |  |  | 750 | 900 |
| 14 | Web services 2 | 1,400 | 100 | 500 | 1,500 | 4,500 | 6,250 | 7,500 | 750 | 750 | 900 |
| 15 | Web services 3 | 1,600 | 120 | 600 | 1,800 | 5,000 | 7,000 | 9,000 | 750 | 750 | 900 |
| 16 | Vehicles 2 | 2,000 | 250–2,000 * |  |  |  |  |  |  | 1,000 | 1,200 |
| 17 | Beverages 1 | 1,800 | 140 | 700 | 2,000 | 5,500 | 7,500 | 9,500 | 1,000 | 1,000 | 1,200 |
| 18 | Chance |  |  |  |  |  |  |  |  |  |  |
| 19 | Beverages 2 | 1,800 | 140 | 700 | 2,000 | 5,500 | 7,500 | 9,500 | 1,000 | 1,000 | 1,200 |
| 20 | Beverages 3 | 2,000 | 160 | 800 | 2,200 | 6,000 | 8,000 | 10,000 | 1,000 | 1,000 | 1,200 |
| 21 | Park |  |  |  |  |  |  |  |  |  |  |
| 22 | Airlines 1 | 2,200 | 180 | 900 | 2,500 | 7,000 | 8,750 | 10,500 | 1,250 | 1,250 | 1,500 |
| 23 | Chance |  |  |  |  |  |  |  |  |  |  |
| 24 | Airlines 2 | 2,200 | 180 | 900 | 2,500 | 7,000 | 8,750 | 10,500 | 1,250 | 1,250 | 1,500 |
| 25 | Airlines 3 | 2,400 | 200 | 1,000 | 3,000 | 7,500 | 9,250 | 11,000 | 1,250 | 1,250 | 1,500 |
| 26 | Vehicles 3 | 2,000 | 250–2,000 * |  |  |  |  |  |  | 1,000 | 1,200 |
| 27 | Restaurants 1 | 2,600 | 220 | 1,100 | 3,300 | 8,000 | 9,750 | 11,500 | 1,500 | 1,500 | 1,800 |
| 28 | Restaurants 2 | 2,600 | 220 | 1,100 | 3,300 | 8,000 | 9,750 | 11,500 | 1,500 | 1,500 | 1,800 |
| 29 | Developers 2 | 1,500 | ×100 / ×250 ** |  |  |  |  |  |  | 750 | 900 |
| 30 | Restaurants 3 | 2,800 | 240 | 1,200 | 3,600 | 8,500 | 10,250 | 12,000 | 1,500 | 1,500 | 1,800 |
| 31 | Police |  |  |  |  |  |  |  |  |  |  |
| 32 | Hotels 1 | 3,000 | 260 | 1,300 | 3,900 | 9,000 | 11,000 | 12,750 | 1,750 | 1,750 | 2,100 |
| 33 | Hotels 2 | 3,000 | 260 | 1,300 | 3,900 | 9,000 | 11,000 | 12,750 | 1,750 | 1,750 | 2,100 |
| 34 | Chance |  |  |  |  |  |  |  |  |  |  |
| 35 | Hotels 3 | 3,200 | 280 | 1,500 | 4,500 | 10,000 | 12,000 | 14,000 | 1,750 | 1,750 | 2,100 |
| 36 | Vehicles 4 | 2,000 | 250–2,000 * |  |  |  |  |  |  | 1,000 | 1,200 |
| 37 | Wealth tax |  |  |  |  |  |  |  |  |  |  |
| 38 | Startups 1 | 3,500 | 350 | 1,750 | 5,000 | 11,000 | 13,000 | 15,000 | 2,000 | 2,000 | 2,400 |
| 39 | Chance |  |  |  |  |  |  |  |  |  |  |
| 40 | Startups 2 | 4,000 | 500 | 2,000 | 6,000 | 14,000 | 17,000 | 20,000 | 2,000 | 2,000 | 2,400 |

\* Vehicles: 250 / 500 / 1,000 / 2,000 depending on how many unmortgaged Vehicles the owner has.
\*\* Developers: the dice total × 100 with one owned, × 250 with both.

---

Play: [monka.space](https://monka.space/?utm_source=github&utm_medium=referral&utm_campaign=monka_handbook&utm_content=board) · Rules: [How a match works](match-rules.md)
