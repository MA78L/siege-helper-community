# Siege Helper Community 1.0

Open a Siege tower in Summoners War and check the Summoners War Exporter (SWEX) log for counters you can build. A win rate shows recorded results. **Seen 3×** means three distinct sources show that matchup. The outcome is unknown, so these sightings never count as wins or losses.

**Enable & share** sends guild attacks and defenses to the shared pool, including past results from SWGT Logger files and Community captures for **all accounts and guilds in your SWEX folder**. Sharing starts when you turn it on. [What gets shared](#what-gets-shared)

**[Download Siege Helper 1.0](https://github.com/MA78L/siege-helper-community/releases/download/v1.0/siege-helper-community.asar)** · 52.8 MiB · [Terms of use](TERMS.md)

© 2026 MA78L · Free for personal, non-commercial use. Share the official link with your guild. Redistribution and resale require written permission.

You only need the ASAR and SWEX. No separate Monster Inventory plugin, SWGT account or API key is required.

## Getting started

1. Close SWEX. Put `siege-helper-community.asar` in `Summoners War Exporter Files/plugins`. Replace the previous file if you’re updating.
2. Open SWEX and go to **Settings → Plugins → SiegeHelperCommunity**. Check which accounts share this folder before you turn on **Enable & share**. If you’re upgrading, check the existing setting. Hover over any setting for help.
3. Enable **ProfileExport** for the default **My monsters only** filter. Start the SWEX proxy and the game. Open a tower for counters. Visit **Siege Info → Attack** and **Defense** to record both sides.

**Just want counters?** Uncheck **Show build ideas**, **Show top defenses** and **Show who attacked whom**. You can turn each one back on separately. These switches only change what you see. **Enable & share** controls the plugin and its uploads.

<details>
<summary>See the default settings in SWEX</summary>

<img src="docs/Settings.png" width="380" alt="SiegeHelperCommunity settings before activation. Enable and share is off. Target rank is Auto and the counter limit is five.">

</details>

## What you’ll see

Open a tower to see counters in the SWEX log. On the Siege map, expand a monster under **Build next** to see where you could use it. In this example, Rica needs two more skill-ups for the team in row 5. Row 4 has a speed warning.

<img src="docs/Counters-and-builds.png" width="752" alt="Five counters for Fiona, Lamiella and Driana. The expanded Rica build shows Velajuel, Rica and Kumar with four wins in five battles against that defense.">

- **Target rank** defaults to Auto. It uses your current rank, the recent level of your guild over up to six Sieges and stronger towers. You can also type G3, G2, High G1, Mid G1, Low G1, G1, P1–P3, C1–C3, F1–F3 or All. The target only affects what you see.
- **Stars** show the rank for each matchup. Recorded counters use the defending guild’s rank. Top defenses use the attackers’ rank. Each rank has its own win rate. G2 and High G1 targets prefer results against G3 and G2, then High G1. Lower targets can also use higher-level results.
- **G1 bands** are local conventions. High covers ranks 101–200, Mid 201–400 and Low 401+ within G1. Siege rankings and guild profiles can establish a guild’s placement around the start of the battle. **Exact rank only** limits results to the selected rank. Exact G1 covers every G1 band. **All** combines all results, including unknown ranks.
- **Placement unknown** marks G1 counters without a reliable placement. At G2, High G1 and Mid G1 they appear only if no eligible counter matches your filters. Local results take priority. **Recent Top 100** means a qualifying local sample against opponents seen in the Top 100 on at least two days in the four weeks before the Siege. This hint only changes the order of alternatives. It never grants High G1 status. G3 and exact rank filters stay strict.
- **Recommended counters** need 5+ battles and at least 80% wins. Ranked pool results also need wins in two different Sieges. **My attacks** can show your own results after two battles. Additional counters may have smaller samples or just a **Seen** count. Check turn order before using a team flagged **Info needed**.
- **Build ideas** use your recent battles, the shared pool, observed matchups and your box. **Build next** shows up to ten suggestions. Open the Summoned Monster Shrine to refresh stored skill-ups, then re-enter the Siege map.
- **Top defenses** ranks up to five teams per tower type (4★ and 5★) by win rate. Each team needs at least five wins and appearances in three different Sieges. A defense counts even when the attacking team is hidden.
- **Show who attacked whom** gives you the attack counts between guilds in the current three-guild Siege.

Community counters and defense rankings refresh automatically at startup and during Siege. If a newer plugin is available, the SWEX log shows a download link on the first successful sync after startup. Replace the ASAR manually with SWEX closed.

Everyone starts with the same shared pool. Your monster box and local results change which teams you see. Some defenses still have no qualifying counter. Open **Siege Info → Attack** after your battles to help fill those gaps. Check runes and speed before attacking.

## What gets shared

When you enable sharing, the plugin registers your installation with Supabase. Completed attacks contribute both teams. Defense reports contribute only the defending team. Each report includes the result, day, both guilds’ Siege ranks when available and hashed identifiers. For G1, the plugin shares the placement band when known. Exact placements stay on your device. The plugin combines the Siege, battle time and player IDs into a single hash on your device so reports from both sides can be matched. Only complete attacks contribute to counters. Known battles below Fighter 1 are excluded.

Other players see aggregated counters and defense rankings. Supabase matches G1 bands across installations using a hash of the server, Siege and guild. The helper uses local in-game observations first, then matching community reports. For missing G1 placements on a live European map it can query SWGT’s public leaderboard with the server and public guild ID. SWGT sees your IP address. No login is sent. Profiles, exact places, Top 100 history, runes, names, original player IDs and raw logs stay on your device. Keep your local data folder private.

Turn off **Enable & share** to stop the plugin and future uploads. Previously shared battles stay in the pool.

## Feedback

[Report an issue](https://github.com/MA78L/siege-helper-community/issues) with your SWEX version, what you clicked and what you expected to see. Please leave out account exports, raw logs, installation keys and player names.

If Siege Helper saves you time, you can [support MA78L on Ko-fi](https://ko-fi.com/ma78l). It’s entirely optional.
