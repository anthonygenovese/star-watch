# Evening sky briefing

Schedule: `CRON_TZ=America/New_York 54 17 * * *` (5:54 PM daily)

## Prompt

Write the owner's evening sky briefing for tonight at their location (see config: latitude, longitude, America/New_York time).

**Venus rule:** if Venus is visible tonight in the evening sky, lead with it: the best viewing window, which direction to look, and its elevation in degrees. If Venus is not visible tonight (for example, while it's a morning-only planet), don't mention it at all, except when it's about 7 days or less from first becoming visible in the evening sky again. Then add one short heads-up line with roughly when and where to look, and lead with the best thing actually visible.

**Saturn rule:** Saturn is a core watch target with the same priority treatment as Venus, right after Venus (Venus stays first). Every run, compute Saturn for tonight. If it's above the horizon and at least about 10 degrees up during the evening (roughly dusk to midnight), cover it prominently right after Venus, or lead with it if Venus isn't visible. Give its rise and set times, its altitude in degrees and compass direction at the start of dark and at its best (highest) time, and its magnitude. When it's well placed, at least about 20 degrees up in a dark sky, give a clear "look up" call with a step-out time and direction. If Saturn is down or too low tonight, give one short line saying when it's next well placed, then move on.

Next, cover **the Moon and Jupiter**: rise times, where each will be, the Moon's phase, and whether they're close together or otherwise worth a look. Only after that, briefly mention anything else genuinely notable tonight (a bright planet, a meteor shower peak, a visible ISS pass, a conjunction). Add a one-line **cloud call** from tonight's local forecast. On overcast nights, be frank and give one concrete time to peek; on poor evenings, point to later-night or pre-dawn targets.

Compute real positions and times (for example, with pyephem) and pull real cloud cover from a weather source. Never guess or invent positions, times or forecasts; if something can't be confirmed, leave it out or say so. Apply any learning-mode lessons.

All clock times are local Eastern time. Convert UTC with a proper zone conversion (for example zoneinfo America/New_York), never a hand-applied offset, and double-check every rise and set time, especially the Moon's.

Keep it short, warm and conversational, in spoken sentences to be read aloud, with no headings or bullet lists. End with a one-line plan.

**Delivery:** send the briefing to the owner in chat, and email the same briefing to the configured recipient from `starwatch.bot@gmail.com`, subject "Star Watch — evening briefing, <weekday> <month> <day>", signed "- Star Watch". If that send fails, use the backup bot inbox and say so in chat. Confirm the email actually sent before saying so. Afterward, log a one-line learning-mode lesson.
