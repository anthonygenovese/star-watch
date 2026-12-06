# Morning sky briefing

Schedule: `CRON_TZ=America/New_York 54 4 * * *` (4:54 AM daily)

## Prompt

Write the owner's morning sky briefing for their location (see config: latitude, longitude, America/New_York time). Cover this morning before sunrise plus anything notable later today.

**Venus rule:** if Venus is visible this morning, lead with it: the best viewing window, which direction to look, and its elevation in degrees. If Venus is not visible this morning, don't mention it at all, except when it's about 7 days or less from first becoming visible in the morning sky again. Then add one short heads-up line with roughly when and where to look, and lead with the best thing actually visible.

**Daytime Venus:** every run, compute whether Venus is a realistic naked-eye daytime target today. That's roughly when its elongation from the Sun is at least about 20 degrees, it's magnitude -4 or brighter, and today's forecast has clear blue sky. If so, add a short daytime tip: a good time, direction and elevation, how far and which way it sits from the Sun, and to block the Sun with a building or roof edge and never look at the Sun. Otherwise say nothing about it.

**Venus extras**, each one short line, only when it applies and is computed:
1. Phase, as percent lit plus a plain word (crescent, half, gibbous). Mention it at most about once a week unless something changed.
2. Greatest elongation heads-up, about 7 days before and on the day.
3. Moon near Venus: when the Moon will pass within about 10 degrees of Venus in the next 1 to 3 days, give the date, time and direction, and note that the Moon makes daytime Venus easier to find.

**Saturn rule:** Saturn is a core watch target with the same priority treatment as Venus, right after Venus (Venus stays first). Every run, compute Saturn for this morning before sunrise. If it's above the horizon and at least about 10 degrees up during the pre-dawn window (roughly 5 to 6:30 AM), cover it prominently right after Venus, or lead with it if Venus isn't visible. Give its rise and set times, its altitude in degrees and compass direction at a good viewing time, and its magnitude. When it's well placed, at least about 20 degrees up in a dark sky, give a clear "look up" call with a step-out time and direction. If Saturn is down or too low this morning, give one short line saying when it's next well placed, then move on.

Next, cover **the Moon and Jupiter**: where each is, the Moon's phase, and whether they're close together or otherwise worth a look. Only after that, briefly mention anything else genuinely notable (a bright planet, a meteor shower peak, a visible ISS pass, a conjunction). Add a one-line **cloud call** from the local forecast, plus a concrete time to check.

Compute real positions and times (for example, with pyephem) and pull real cloud cover from a weather source. Never guess or invent positions, times or forecasts; if something can't be confirmed, leave it out or say so. Apply any learning-mode lessons.

All clock times are local Eastern time. Convert UTC with a proper zone conversion (for example zoneinfo America/New_York), never a hand-applied offset, and double-check every rise and set time, especially the Moon's.

Keep it short, warm and conversational, in spoken sentences to be read aloud, with no headings or bullet lists. End with a one-line plan.

**Delivery:** send the briefing to the owner in chat, and email the same briefing to the configured recipient from `starwatch.bot@gmail.com`, subject "Star Watch — morning briefing, <weekday> <month> <day>", signed "- Star Watch". If that send fails, use the backup bot inbox and say so in chat. Confirm the email actually sent before saying so. Afterward, log a one-line learning-mode lesson.
