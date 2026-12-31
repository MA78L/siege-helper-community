# Siege Helper Community 1.0.3

Open a Siege tower in Summoners War and check the Summoners War Exporter (SWEX) log for counters you can build. A win rate shows recorded results. **Seen 3×** means three distinct sources show that matchup. The outcome is unknown, so these sightings never count as wins or losses.

**Enable & share** sends guild attacks and defenses to the shared pool, including past results from SWGT Logger files and Community captures for **all accounts and guilds in your SWEX folder**. Sharing starts when you turn it on. [What gets shared](#what-gets-shared)

**[Download Siege Helper 1.0.3](https://github.com/MA78L/siege-helper-community/releases/download/v1.0.3/siege-helper-community.asar)** · 52.8 MiB · [Terms of use](TERMS.md)

© 2026 MA78L · Free for personal, non-commercial use. Share the official link with your guild. Redistribution and resale require written permission.

[What's new in 1.0.3](https://github.com/MA78L/siege-helper-community/releases/tag/v1.0.3) · [Inside the shared pool](#inside-the-shared-pool)

**Already using the original 1.0?** With SWEX closed, replace the ASAR once to get version 1.0.3 and enable future automatic updates. Keep the exact filename `siege-helper-community.asar`. Leave your saved data in place.

You only need SWEX and one ASAR. No separate database, Monster Inventory plugin, SWGT account or API key is required.

## Getting started

<img src="docs/Quickstart.png" width="896" alt="Install the ASAR, enable ProfileExport and Enable &amp; share, start the proxy before login, open both Summoned Monster Shrine tabs, then open a Siege tower.">

<details>
<summary>Text instructions and troubleshooting</summary>

1. Close SWEX. Download **one file**, `siege-helper-community.asar`, and put it in `Summoners War Exporter Files/plugins`. Replace the old copy when updating. The plugin gets community results automatically. You don’t need anyone else’s data folder.
2. Start SWEX. Under **Settings → Plugins**, enable **ProfileExport**. In **SiegeHelperCommunity**, review which accounts use your SWEX folder and turn on **Enable & share**.
3. **Start the proxy before logging into the game.** If the game was already open, close it and log in again. Look for **Community · … counters available** in the SWEX log.
4. Open the **Summoned Monster Shrine** and load both tabs. Your profile already includes the regular monster storage. Reopen the shrine after moving or summoning monsters to refresh it.
5. Enter the **Siege map**, wait a few seconds for the overview, then open a tower. Check the SWEX log and expand **More counters** or **Show more**. For additional guild results, load **Siege Info → Attack** and **Defense**, then reopen the tower. You can also load available past Sieges.

**Missing teams?** Try **Target rank → All**, turn off **Exact rank only** and temporarily uncheck **Counters · My monsters only**. Reopen the same tower. If teams appear, check your rank and profile before restoring your filters. If the community sync failed, check the SWEX log for the error. Opening buildings alone cannot replace a missed login.

</details>

**Just want counters?** Uncheck **Show build ideas**, **Show top defenses** and **Show who attacked whom**. You can turn each one back on separately. These switches only change what you see. **Enable & share** controls the plugin and its uploads.

## Inside the shared pool

You can look up counters in your first Siege. Before anyone else contributed, my SWEX logs already covered **1,216 different defenses**. That includes attacks by my guildmates.

<p align="center">
  <img src="docs/siege-attacks.svg" width="392" alt="7,353 recorded attacks. MA78L’s logs contributed 6,769 (92.1%) and other users added 584 (7.9%).">
  &nbsp;
  <img src="docs/siege-ideas.svg" width="392" alt="Distinct matchups by source. 1,244 from G3 Siege videos, 898 adapted from G1–G3 teams and 471 from public counter guides.">
</p>

I also collected matchups from **367 videos labeled G3** and public counter guides. Where records were sparse, I matched successful G1–G3 offenses to similar defenses. Those ideas are unproven in the new matchup. **Only recorded battles count toward win rates.**

*Snapshot from 31 Dec 2026. Each matchup pairs one offense with one defense. The same matchup can appear in multiple sources.*

**Playing P1–P3?** In a test with every Fire, Water and Wind monster up to nat 4, the plugin showed at least three teams for each of the 245 Punisher defenses we checked. Your box, rank filters and past results can narrow that list. Check **Info needed** before racing a fast defense.

## What you’ll see

Open a tower to see counters in the SWEX log. On the Siege map, expand a monster under **Build next** to see where you could use it. In this example, Rica needs two more skill-ups for the team in row 5. Row 4 has a speed warning.

<img src="docs/Counters-and-builds.png" width="752" alt="Five counters for Fiona, Lamiella and Driana. The expanded Rica build shows Velajuel, Rica and Kumar with four wins in five battles against that defense.">

- **Target rank** defaults to Auto. It uses your current rank, the recent level of your guild over up to six Sieges and stronger towers. You can also type G3, G2, High G1, Mid G1, Low G1, G1, P1–P3, C1–C3, F1–F3 or All. The target only affects what you see.
- **Stars** show the rank for each matchup. Recorded counters use the defending guild’s rank. Top defenses use the attackers’ rank. Each rank has its own win rate. G2 and High G1 targets prefer results against G3 and G2, then High G1. Lower targets can also use higher-level results.
- **G1 bands** are local conventions. High covers ranks 101–200, Mid 201–400 and Low 401+ within G1. Siege rankings and guild profiles can establish a guild’s placement around the start of the battle. **Exact rank only** limits results to the selected rank. Exact G1 covers every G1 band. **All** combines all results, including unknown ranks.
- **Placement unknown** marks G1 counters without a reliable placement. At G2, High G1 and Mid G1 they enter the main recommendations only if no eligible counter matches your filters. Local results take priority. **Recent Top 100** means a qualifying local sample against opponents seen in the Top 100 on at least two days in the four weeks before the Siege. This hint only changes the order of alternatives. It never grants High G1 status. G3 and exact rank filters stay strict.
- **Recommended counters** need 5+ battles and at least 80% wins. Ranked pool results also need wins in two different Sieges. **My attacks** can show your own results after two battles. Check turn order before using a team flagged **Info needed**.
- **More counters** includes smaller community samples and G3 examples. **2/2** means two recorded wins in two fights. **Seen 2×** means two sources showed the matchup without a verified result. Expand **Show more** for the rest. **Other recorded attacks** lists teams with at least one win that fall below 80% in that sample or lost your last attempt. These are for reference only.
- **No record yet** means there is no verified result against this defense. With **Exact rank only** off, Fighter through Punisher and **All** can also show teams that have worked against similar defenses. These suggestions never add to win rates or rank statistics. The helper looks for three options where possible, subject to your box, rank, tower and display limit.
- **Needs building** means you own the team but still need to finish at least one monster. Check the highlighted icons. Monsters in storage and the shrine can count before awakening. Check your resources and runes separately.
- **Build ideas** use your recent battles, the shared pool, observed matchups and your box. **Build next** shows up to ten suggestions. Open the Summoned Monster Shrine to refresh stored skill-ups, then re-enter the Siege map.
- **Top defenses** ranks up to five teams per tower type (4★ and 5★) by win rate. Each team needs at least five wins and appearances in three different Sieges. A defense counts even when the attacking team is hidden.
- **Show who attacked whom** gives you the attack counts between guilds in the current three-guild Siege.

## Updates

- **Battle data** refreshes automatically at startup, after uploads and on the next Siege request once five minutes have passed. Reopen the tower to refresh the card.
- **Plugin files** update through **Settings → App → Auto update plugins (if supported)** in SWEX from revision 1.0.1 onward. SWEX checks GitHub at startup, downloads a newer ASAR, verifies its checksum and applies it on restart. Choose **Restart SWEX** or **Later**. With automatic updates off you can use the download link above. The original 1.0 only shows a link in the log after a successful community sync.

On Windows, revisions 1.0.2 and later can retry a failed SWEX download through Electron’s browser network connection. If the log says **downloaded**, restart SWEX to install it. If you only see **update available**, use the GitHub link to replace the file manually. Keep automatic plugin updates enabled for future downloads.

Everyone starts with the same shared pool. Your monster box and local results change which teams you see. Some defenses still have no qualifying counter. Open **Siege Info → Attack** after your battles to help fill those gaps. Check runes and speed before attacking.

## What gets shared

When you enable sharing, the plugin registers your installation with Supabase. Completed attacks contribute both teams. Defense reports contribute only the defending team. Each report includes the result, day, both guilds’ Siege ranks when available and hashed identifiers. For G1, the plugin shares the placement band when known. Exact placements stay on your device. The plugin combines the Siege, battle time and player IDs into a single hash on your device so reports from both sides can be matched. Only complete attacks contribute to counters. Known battles below Fighter 1 are excluded.

Other players see aggregated counters and defense rankings. A matchup may have just one recorded attack. Supabase matches G1 bands across installations using a hash of the server, Siege and guild. The helper uses local in-game observations first, then matching community reports. For missing G1 placements on a live European map it can query SWGT’s public leaderboard with the server and public guild ID. SWGT sees your IP address. No login is sent. The helper keeps profiles, exact places, Top 100 history, runes, names, original player IDs and raw logs on your device. Keep your local data folder private.

Turn off **Enable & share** to stop the plugin and future uploads. Previously shared battles stay in the pool.

## Feedback

[Report an issue](https://github.com/MA78L/siege-helper-community/issues) with your SWEX version, what you clicked and what you expected to see. Please leave out account exports, raw logs, installation keys and player names.

If Siege Helper saves you time, you can [support MA78L on Ko-fi](https://ko-fi.com/ma78l). It’s entirely optional.
