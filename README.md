# Om's Fitness Journey

Six small habits, every day, through 2027. This is the public scoreboard for Om's
attempt to go from 122 kg to 100 kg by the end of the year.

**See the page: https://omnamasivayam.github.io/daily-six/**

Day one is 1 January 2027. Until then the page shows a countdown.

## The six

1. **No junk or sweets.** One planned treat meal a week, before 7 PM, is fine.
2. **Moved today.** 5,000 steps, the gym or cycling.
3. **Dinner by 7 PM.**
4. **Nothing after dinner.** Water is fine.
5. **In bed by midnight.**
6. **Up by 7:30 AM.**

Keeping five or six of them makes a **win day**. The one rule on top: never miss twice.

## What the page shows

- Where things stand today, in one line, and the habit most worth working on
- The win streak, which follows the rule: one short day is forgiven, two in a row end it
- A week in review, every Sunday
- How often each habit is kept, and milestones for weight, win days, cycling and steps
- Weight lost against the plan, with the trend and an estimated finish date after
  four weekly weigh-ins
- A five-week calendar; tap a day to see which habits were kept
- Steps, bike rides and sleep for the last seven days, from a Garmin watch, and
  whether the movement target was met by walking 5,000 steps or by a ride
- Two-week patterns: average steps and sleep, distance cycled, how steady bedtime is, and a chart
  of when each night's sleep started and ended

- Messages from visitors, once they are switched on
- A notice when the numbers have stopped updating

On a computer everything sits side by side. On a phone it is split into tabs.

## How it works

The page is one HTML file with no framework and no build step. It reads its
numbers from `data.json` in this repo.

```
Garmin watch, habit ticks, weigh-ins
        ↓
scheduled GitHub Actions job (in a separate private repo)
        ↓
data.json  →  index.html on GitHub Pages
```

The job is scheduled to run several times a day. It publishes only the fields
listed below and drops everything else.

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, styles and script |
| `data.json` | The numbers it shows |
| `pattern.svg` | The fitness line art in the background |

### `data.json`

| Field | Meaning |
|---|---|
| `updated` | Date of the latest update |
| `start` | First day of the challenge |
| `startKg`, `goalKg` | Starting and target weight |
| `lostKg` | Kg lost, used only when there are no weigh-ins |
| `weights` | Weigh-ins by date, in kg |
| `days` | Habits by date, as six digits in the order above: `1` kept, `0` missed |
| `garmin` | Steps, bedtime, wake time and minutes slept, by date |
| `rides` | Bike rides by date: total `km` (`null` if not recorded), total `min` and `count` of rides |

For example, `"2027-01-05": "111011"` under `days` means every habit except
number 4 was kept.

## Messages

GitHub Pages can't store anything, so messages live in a Google Sheet behind a
small Google Apps Script. Its web address goes in `NOTES_URL` near the end of
`index.html`. While that is empty, the messages section stays hidden.

## Run it locally

The page has to be served, because browsers block it from reading `data.json`
when it is opened straight from disk:

```
git clone https://github.com/omnamasivayam/daily-six.git
cd daily-six
python -m http.server 8000
```

Then open http://localhost:8000.
