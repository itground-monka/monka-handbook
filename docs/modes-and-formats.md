# Modes and formats

*Checked against the game on 21 December 2026 · [Русская версия](ru/modes-and-formats.md)*

Monka has three modes and four table formats. Every player joins from their own device and account; a table holds at most four players.

## Formats

| Format | Players | How to win |
|---|---|---|
| Duel | 2 | The last player left wins |
| Free-for-all, 3 players | 3 | The last player left wins |
| Free-for-all, 4 players | 4 | The last player left wins |
| 2v2 | 4, in two teams of two | The last team left wins |

<p align="center"><img src="images/formats-en.webp" width="640" alt="A four-player Monka room with timers before the match starts"></p>
<p align="center"><img src="images/teams-2v2-en.webp" width="640" alt="A 2v2 Monka room: two teams of two players"></p>

In 2v2 each player has their own token, companies and cash. Teammates can send each other money with a money-only trade, which is allowed only inside a team. Teammates still pay each other rent, and if one teammate goes bankrupt or surrenders, the whole team is out. Turns alternate between the teams.

Full guides: [2v2 team matches](https://monka.space/articles/team-matches/) · [Board games for four players](https://monka.space/articles/four-players/)

## Modes

| | Casual | Fast | Competitive |
|---|---|---|---|
| Russian name | Обычный | Быстрый | Рейтинговый |
| Pace | Normal | Quick | Quick |
| Starting cash | 15,000 | 17,500 | 17,500 |
| Third "fast" die | No | From round 7 | From round 7 |
| Rating changes | No | No | Yes |
| Formats | Duel, 3, 4, 2v2 | Duel, 3, 4, 2v2 | Duel, 3, 4, 2v2 |
| In-match loan | With VIP | With VIP | For everyone |

<p align="center"><img src="images/modes-en.webp" width="640" alt="Quick start in the Monka lobby: Casual, Fast and Competitive match types"></p>

- **Casual** is the calm way to learn and to play with friends. Upgrades inside a niche must be built evenly.
- **Fast** adds a third die from round 7, shortens the mortgage deadline and starts with more cash, so matches move faster.
- **Competitive** is ranked play with seasons and ranks; see [Ranked play](ranked.md). Free-for-all tables are found through the matchmaking queue; a 2v2 pair can prepare in a room before searching.

Any room can be created **without timers** for a relaxed game with friends.

The data is also in [`data/modes.csv`](../data/modes.csv).

## The fast die (Fast and Competitive)

From round 7 a third die joins the roll. Its faces are 1, 2, 3, **Bus** and **M1**:

- **Bus** — you choose to move by the first die, the second die or their sum.
- **M1** — after your move resolves, your token jumps to the nearest unowned company ahead; if there is none, to the nearest opponent company that is not mortgaged.
- **Triple** — if all three dice show the same number, you move to any cell you choose.

## Bots

| Where | What you get |
|---|---|
| Casual and Fast tabs of the lobby | Bot rooms: a duel ladder Levi → Sharky → Eva → Botti, where each bot unlocks after you beat the previous one, and a table of one player against three bots |
| Competitive | A Bot Match: a duel against one of the two strongest bots, Eva or Botti |

Bot matches use the same dice as everyone else; bots get no special luck.

## How long a match takes

Median length of finished matches on monka.space over 90 days before 21 December 2026:

| Mode and format | Median |
|---|---|
| Casual duel, two people | 9.8 min |
| Fast duel, two people | 14.6 min |
| Fast duel against a bot | 9.7 min |
| Fast, four players with bots | 18.3 min |
| Competitive duel against a bot | 18.4 min |

There is no fixed time limit. After 40 minutes (30 at quick pace) passing the Spawn point no longer pays, and from 50 minutes (40 at quick pace) a growing share of every rent goes to the bank, so long matches come to an end. See [How a match works](match-rules.md#late-game).

---

Play: [create a room on monka.space](https://monka.space/?utm_source=github&utm_medium=referral&utm_campaign=monka_handbook&utm_content=modes) · Full guide: [How to play Monka](https://monka.space/basics/)
