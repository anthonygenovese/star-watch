# Star Watch

Star Watch is a Grok Bot template for short, read-aloud sky briefings, twice a day, for the owner's location. It tells you when to step outside, which way to face, and how high to look.

## Daily schedule

| Routine | When (America/New_York) | Cron |
|---|---|---|
| Morning sky briefing | 4:54 AM daily | `CRON_TZ=America/New_York 54 4 * * *` |
| Evening sky briefing | 5:54 PM daily | `CRON_TZ=America/New_York 54 17 * * *` |

The full routine prompts are in [`routines/`](routines/).

## Briefing order

1. **Venus** comes first, but only when it's actually visible in that sky (morning or evening). Otherwise it isn't mentioned, except for a one-line heads-up when it's about 7 days from returning.
2. **Saturn** is second, a core target with the same treatment as Venus. It leads when Venus is down. When it's at least about 10 degrees up, the briefing gives rise and set times, height in degrees, compass direction, and magnitude. At about 20 degrees or higher in a dark sky, it adds a clear "look up" call with a step-out time and direction. When Saturn is down or too low, there's one line on when it's next well placed.
3. **The Moon and Jupiter**: where each is, rise and set times, the Moon's phase, and whether they're close together.
4. **Anything else notable**: a bright planet, a meteor shower peak, a visible ISS pass, a conjunction.
5. **Cloud call**: a frank one-line forecast, such as "stay-inside night" or "clear, worth heading out", plus one concrete time to check.

Morning briefings also include Venus extras when they apply: a daytime-Venus tip (at least about 20 degrees from the Sun, magnitude -4 or brighter, clear sky, with the Sun-safety line), a weekly phase note, a greatest-elongation heads-up, and a heads-up when the Moon passes within about 10 degrees of Venus.

## Style

- Short, warm, spoken sentences, ready to read aloud. No headings or bullet lists in the briefing itself.
- Real computed positions only (for example, pyephem) and real cloud cover from a weather source. Never guess.
- All times local Eastern, converted with a proper time-zone library, and rise and set times double-checked.
- Spatial cues land well: a fist at arm's length is about 10 degrees, and directions like "turn around and face southwest" help.
- End with a one-line plan, for example "step out at 5:55 for Venus and the Moon, then look again at 10 for daytime Venus."

## Delivery

Each briefing goes to the owner's Grok Bot chat and is emailed from the bot's own sender, `starwatch.bot@gmail.com`, signed "- Star Watch". Set the recipient to your own inbox in `config.example.md`. If the primary sender fails, a backup bot inbox is used and the chat says so.

## Learning mode

After every briefing, the bot logs a one-line lesson about what the forecast and sky actually did and what the owner reacted to, and it applies those lessons to the next run.

## Setup

1. Import the template into Grok Bot.
2. Fill in `config.example.md` with your location, time zone and recipient email.
3. Create the two routines from `routines/` with the schedules above.
