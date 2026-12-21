# Premier League dashboard

A one-page Premier League dashboard for people who don't follow football closely but want to keep up with the conversation. It shows live scores, results, highlights, the league table and the news. It also has club guides and a "Talk football" page of ready-made lines for chatting with fans.

**Live site:** https://danilo-piga.github.io/premier-league-dashboard/

The page is styled like a vintage football poster or an old match programme. It uses aged paper textures, terracotta, olive, dusty blue and mustard colours, ink outlines and a checkered band.

---

## Contents

- [What's on the site](#whats-on-the-site)
- [Using it on your phone](#using-it-on-your-phone)
- [How it works](#how-it-works)
- [Data source](#data-source)
- [Running it locally](#running-it-locally)
- [Updating the site](#updating-the-site)
- [Editing the content](#editing-the-content)
- [Design](#design)
- [Known limits](#known-limits)
- [Credits](#credits)

---

## What's on the site

The top menu has five pages. Each one has its own address, so the browser's back button works and you can bookmark any of them.

### All matches (home)

| Section | What it shows |
| --- | --- |
| **Catch up in 30 seconds** | A plain-English summary of the league. It says who is top and by how much, who is in the relegation zone, the biggest recent scoreline, any surprise result and the next big game. |
| **Your teams** | A small card for each team you follow. Each card shows the league position, last result, next game, form over the last five games (W/D/L), the top headline and the mood to expect from that team's fans. |
| **League table** | The full table, shown beside the catch-up. Coloured edges mark the Champions League places, other European places and the relegation zone. Teams you follow are highlighted. |
| **Live now** | Matches being played right now, with the score and the minute. Only shown while a game is on. |
| **Coming up** | Fixtures for the next few matchdays, grouped by day. |
| **Latest results** | Recent results with goalscorers and a one-line match report. Each one has a **Watch highlights** button. |
| **In the news** | The latest Premier League stories from ESPN. |

### My teams only

The same match lists, cut down to the teams you follow, with your team cards at the top.

### Clubs (`#clubs`)

Tabs for **Arsenal, Tottenham, Chelsea and Liverpool**. Each club page has:

- **Right now:** live league position, last game, next game and recent form.
- **Say this to a fan today:** conversation lines based on the latest result.
- **The story so far:** a timeline of the club's key eras.
- **Trophy cabinet:** major honours and when they were last won.
- **Legends to know:** players and managers worth knowing about.
- **Club words:** nicknames, chants and rivalries.
- **Latest news:** stories about that club.

### Talk football (`#talk`)

- **Observe, bluff, pivot:** three steps for joining a football chat. Each step has an "Another one" button for a fresh line.
- **Lines for this week:** lines built from the real latest results.
- **Cheat sheet:** what to say when a fan's team lost, won, got a controversial call, or when you get caught out.
- **Football basics:** a glossary of terms like points, goal difference, top four, relegation, derby, clean sheet and VAR.

### Rules (`#rules`)

The rules of football in plain English, based on the IFAB Laws of the Game 2026/27 and the Premier League's rules for 2026/27. Jump links at the top lead to each section:

- **The basics:** teams, goals, 90 minutes plus added time, and draws.
- **The officials:** the referee, assistants, fourth official, VAR, and the captain-only rule.
- **Offside:** a simple diagram and the rule in steps.
- **Fouls and cards:** fouls, advantage, yellow and red cards, bans, handball, penalties and diving.
- **Restarts:** kick-offs, throw-ins, goal kicks, corners, free kicks and drop balls.
- **Squads and subs:** five substitutes, concussion subs, 25-man squads and transfer windows.
- **How the league works:** points, tie-breakers, European places and relegation.
- **Rule changes:** the 8-second goalkeeper rule, 5-second restarts, 10-second substitutions and other recent changes.
- **Sound like you know the rules:** a few lines to use during a match.

### Following teams

Tap **+ Follow teams** (or **Edit teams**) in the header, type a team name and tap to follow or unfollow. Your choices are saved in your browser (`localStorage`), so they stay on each device. Arsenal is followed by default until you change it.

### Highlights

**Watch highlights** opens a player with the match clips from ESPN. Clips usually appear an hour or two after full time.

### Automatic refresh

While a match is live, scores refresh every minute, and again when you come back to the tab. Otherwise they refresh every 10 minutes. The **Refresh** button updates everything straight away.

---

## Using it on your phone

1. Open https://danilo-piga.github.io/premier-league-dashboard/ in Safari (iPhone) or Chrome (Android).
2. **iPhone:** tap Share, then **Add to Home Screen**.
   **Android:** tap the ⋮ menu, then **Add to Home screen**.
3. It now opens like an app from your home screen.

---

## How it works

Everything lives in a single file, `index.html`, with its HTML, CSS and JavaScript inline. There is no build step, no framework and no server code. GitHub Pages serves the file as it is.

- **Pages:** one page with hash-based views: no hash for home, `#mine`, `#clubs`, `#talk` and `#rules`. The `render()` function draws the current view into `<main>`.
- **Loading data:** `load()` fetches the scoreboard, standings and news at the same time. It then fetches each matchday around today one by one (the feed doesn't accept date ranges). Followed teams and the selected club also get their own schedule and news.
- **Team list:** built from the standings and scoreboard. The feed's `/teams` endpoint blocks requests from other websites, so it isn't used.
- **Dark mode:** follows your device setting. On dark backgrounds the page uses ESPN's dark-background crests, for example the white Spurs cockerel.
- **Saved settings:** these `localStorage` keys are used:
  - `pl-dash-follow`: the teams you follow
  - `pl-dash-follow-club`: the last club tab you opened

### Also runs as a Claude Mac app

The same file is also a Claude artifact that can be installed as a Mac app. Claude artifacts can't fetch from other websites, so when the page runs as an installed app, it asks once for permission. After that it downloads data, crests and clips with the Mac's built-in `curl`. In a normal browser it uses ordinary `fetch`. The manifest tag at the top of `index.html` (`claude-artifacts-manifest`) is only used by the Mac app, and normal browsers ignore it.

---

## Data source

All live data comes from ESPN's public JSON feed. It needs no key and allows requests from other websites (CORS).

| Data | Endpoint |
| --- | --- |
| Scores and fixtures | `https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/scoreboard?dates=YYYYMMDD` |
| Match details and highlight clips | `.../soccer/eng.1/summary?event={id}` |
| League table | `https://site.api.espn.com/apis/v2/sports/soccer/eng.1/standings` |
| League news | `.../soccer/eng.1/news` |
| Club news | `.../soccer/eng.1/news?team={id}` |
| Club schedule | `.../soccer/eng.1/teams/{id}/schedule` |

Useful team ids: Arsenal `359`, Tottenham `367`, Chelsea `363`, Liverpool `364`, Man City `382`, Man Utd `360`, Newcastle `361`.

The Premier League has no official public API. Its own site uses undocumented feeds that can change without notice, so this project uses ESPN.

> This is an unofficial fan project. It is not affiliated with or endorsed by the Premier League, ESPN or any club. ESPN's feed is undocumented and may change.

---

## Running it locally

Open `index.html` in any modern browser. Nothing needs to be installed.

To test the address-based pages, serve the folder with a small local server, for example:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Live data needs an internet connection. If the feed can't be reached, the page says so and offers a Refresh button.

---

## Updating the site

1. Edit `index.html`.
2. Commit and push to `main`.
3. GitHub Pages republishes automatically, usually within a minute. If you still see the old version, refresh the page.

GitHub Pages is set up to serve from the `main` branch root. The empty `.nojekyll` file tells Pages to serve the file exactly as it is.

---

## Editing the content

The live parts (scores, table, news, positions, form) update on their own. The written content lives in a few objects inside `index.html`:

| Object | What it holds |
| --- | --- |
| `CLUBS` | Each club's intro, eras, trophies, legends, lingo and conversation lines. The key is the ESPN team id. |
| `CLUB_ORDER` | The order of the club tabs. Add a team id here and in `CLUBS` to add a new club. |
| `TALK` | The Observe, Bluff and Pivot lines. |
| `BASICS` | The football basics glossary. |
| `RULES` | The Rules page sections. Each section has a title and a list of rule cards. |

A monthly check (on the 1st of each month) reviews each club's static history for new developments, such as manager changes, trophies or big transfers, and updates `CLUBS` when something has changed.

---

## Design

| Element | Value |
| --- | --- |
| Terracotta red | `#df5a3c` |
| Olive / sage | `#9b9a6c` |
| Dusty blue | `#7f9cba` |
| Mustard gold | `#c79a2a` |
| Cream paper | `#f4ecd8` |
| Ink | `#2b2420` |
| Page titles and score headlines | Kanit Black Italic (free stand-in for VT Redzone Classic) |
| Club page headings | ITC Avant Garde Gothic Bold from Adobe Fonts (same web project) |
| Section headings | Prohibition from Adobe Fonts (web project `zhp5rto`, loaded from use.typekit.net), with Big Shoulders Display as the fallback |
| Body, labels and buttons | Questrial (stand-in for ITC Avant Garde Gothic) |
| Script accents | Yellowtail |
| Numbers and Swiss cards | Archivo |

| Scoreboard numbers and headings | Archivo (900) |

**Score cards** borrow from minimalist infographic match posters. Each card is split down the middle in the two teams' colours, with huge score numerals, goalscorers under each name, a possession bar, a hatched pitch showing who had more of the ball, and bars for shots, shots on target and corners. Team colours are a muted, printed-ink palette in `TEAM_COL`, keyed by ESPN team id. When two teams' colours clash, the away team switches to its second colour.

**Upcoming matches** use a Swiss-style departures-board card: a kick-off bar, the time in large type, a colour square for each team and a green circle counting down the days. The parts animate in one after another.

**Illustrations:** flat player figures, drawn in code, wear each club's kit. They appear in a "Matchday moments" poster on the home page, on your team cards, beside each Rules section, on the Talk football page and on the club pages. Each club page also has an engraved-style drawing of its stadium, with capacity and a key fact. Team cards show a Swiss station clock set to the next kick-off.

**Contrast:** stat bars sit on a cream panel so they always stand out. Pitch hatching uses a darker shade of each team's colour. When a crest would disappear into its card colour, the page uses ESPN's white crest (Liverpool, Spurs, Forest) or puts the crest on a cream disc.

**Motion:** the header pennant swings in, pages fade in when you switch, and cards rise into view as you scroll. Scores roll up, the pitch hatching wipes across to the possession split, and stat bars grow. On the Rules page, animated pitch diagrams explain goals, offside, penalties, restarts and the goalkeeper's 8 seconds. They only play while on screen, and each has a Replay button. If your device asks for reduced motion, everything stays still.

Fonts come from Google Fonts. Cards have ink outlines, offset shadows and rounded corners. The paper grain is an inline SVG noise texture.

---

## Builds and version history

Every release has a build number, shown in a badge at the bottom of every page. The badge links to the **[version history](https://danilo-piga.github.io/premier-league-dashboard/versions/)**, a visual timeline of every build. Each build has desktop, phone and feature screenshots, plus a plain-English list of what changed. You can print the page or save it as a PDF to use as a case study.

To release a new build:

1. Bump `BUILD` near the top of the script in `index.html`.
2. Add an entry to the `BUILDS` list in `versions/index.html`.
3. Save its screenshots as `versions/img/build-N-desktop.jpg`, `build-N-phone.jpg` and `build-N-feature.jpg`.

Screenshots use the same sample week of data, so the builds compare fairly. Git keeps every version too: each commit's `index.html` is that build's full code.

---

## Known limits

- **Data timing:** scores, clips and stories come from ESPN. They can lag by a minute or two, and highlight clips appear a little after full time.
- **Club history:** the history, trophies and legends are written by hand and checked monthly, so very recent events may take a few weeks to appear.
- **Saved teams:** followed teams are saved per browser, so your phone and computer each keep their own list.
- **Claude preview:** opening the file inside Claude's preview panel shows "Offline", because previews can't load live data. Use the live site or the installed Mac app instead.

---

## Credits

- Live data, crests, news and highlight clips: ESPN.
- Built with [Claude](https://claude.ai).
