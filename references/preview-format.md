# Preview format and team colors

## Betting confidence meter

Show one meter per game, for single-game previews, detailed reports, and every row or card in a slate. Place it on the **Best angle** line or in its table cell. Tie the meter to the selected market and quoted price. Keep the outright **Winner pick** separate, even when the best angle is a moneyline.

| Tier | Meter | Meaning |
| --- | --- | --- |
| **Pass** | 🟥⬜⬜⬜ | No bet at the current price or while key information is pending. |
| **Lean** | 🟧🟧⬜⬜ | Watchlist only. |
| **Moderate** | 🟨🟨🟨⬜ | Recommended at the quoted selection and price. |
| **Strong** | 🟩🟩🟩🟩 | Highest qualitative tier at the quoted selection and price. |

Use the [edge criteria](edges.md) to select a tier. Fill blocks from left to right and keep the tier label visible. The blocks show qualitative betting confidence and carry no numerical or win-probability meaning. Use `[■□□□]`, `[■■□□]`, `[■■■□]`, and `[■■■■]` if emoji are unavailable.

Use the Pass meter with a short reason when there is no supported selection. If a specific angle was evaluated and passed over, show its selection and price when known, followed by what keeps it a pass. If the best angle is a Lean, show its orange meter and label it watchlist only while passing on a recommendation. For a status-only game, use the Pass meter and the reason tied to its status.

- **Best angle** 🟥⬜⬜⬜ **Pass** · Waiting for a starter's status.
- **Best angle** 🟧🟧⬜⬜ **Lean** · Los Angeles Lakers +4.5 (-110) · Watchlist only.
- **Best angle** 🟨🟨🟨⬜ **Moderate** · Under 228.5 (-110).

## Team name colors

Color the away and home team names individually in the matchup header or slate row. Keep the team names visible as text, including when they share similar colors. Use the palette below with a light background. On a dark or unknown background, use a light name background (`#F3F4F6`) where supported. Keep the confidence meter colors independent of team colors.

Use the surface's native text-color styling where supported. A renderer that supports KaTeX inline color can use `$\colorbox{#F3F4F6}{\textcolor{#552583}{\textbf{Los Angeles Lakers}}}$`. Render it inline outside code formatting. On plain Markdown surfaces without text color, pair each name with its palette marker and keep the name in normal or bold text. For example, 🟪 Los Angeles Lakers at 🟩 Boston Celtics. In plain text without emoji, use the two team names alone.

These display colors are based on primary or alternate brand colors, with lighter colors darkened for readability on the light background. Use canonical team IDs from the [team profiles](team-profiles.md). [ESPN NBA team colors](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/teams)

| Team ID | Text color | Markdown marker |
| --- | --- | --- |
| ATL | `#C8102E` | 🟥 |
| BKN | `#000000` | ⬛ |
| BOS | `#008046` | 🟩 |
| CHA | `#007A91` | 🟦 |
| CHI | `#CE1141` | 🟥 |
| CLE | `#860038` | 🟥 |
| DAL | `#0064B1` | 🟦 |
| DEN | `#8D6B0A` | 🟨 |
| DET | `#1D428A` | 🟦 |
| GSW | `#1D428A` | 🟨 |
| HOU | `#CE0E2D` | 🟥 |
| IND | `#846C03` | 🟨 |
| LAC | `#C8102E` | 🟥 |
| LAL | `#552583` | 🟪 |
| MEM | `#576D9D` | 🟦 |
| MIA | `#98002E` | 🟥 |
| MIL | `#00471B` | 🟩 |
| MIN | `#266092` | 🟦 |
| NOP | `#826C3E` | 🟨 |
| NYK | `#AC5916` | 🟧 |
| OKC | `#0074B9` | 🟦 |
| ORL | `#0150B5` | 🟦 |
| PHI | `#1D428A` | 🟦 |
| PHX | `#29127A` | 🟪 |
| POR | `#CC3236` | 🟥 |
| SAC | `#5A2D81` | 🟪 |
| SAS | `#000000` | ⬛ |
| TOR | `#D91244` | 🟥 |
| UTA | `#4E008E` | 🟪 |
| WAS | `#D91633` | 🟥 |
