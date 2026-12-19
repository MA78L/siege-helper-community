# Siege Helper Community

Open a Siege tower in Summoners War to see counters and win rates in the Summoners War Exporter (SWEX) log. Every matchup comes from recorded battles.

**Enable & share** sends guild attacks and defenses to the shared pool, including past results from SWGT Logger files and Community captures for **all accounts and guilds in your SWEX folder**. Sharing starts when you turn it on. [What gets shared](#what-gets-shared)

**[Download the SWEX plugin · Beta](https://github.com/MA78L/siege-helper-community/releases/download/beta/siege-helper-community.asar)** · 52.4 MiB · [Terms of use](TERMS.md)

© 2026 MA78L · Free for personal, non-commercial use. Share the official link with your guild. Redistribution and resale require written permission.

You only need the ASAR and SWEX. No separate Monster Inventory plugin, SWGT account or API key is required.

## Getting started

1. Close SWEX. Put `siege-helper-community.asar` in `Summoners War Exporter Files/plugins`. Replace the previous file if you’re updating.
2. Open SWEX and go to **Settings → Plugins → SiegeHelperCommunity**. Turn on **Enable & share**, even if you used the previous build. Hover over any setting for help.
3. Enable **ProfileExport** for the default **My monsters only** filter. Start the SWEX proxy and the game. Open a tower for counters. Visit **Siege Info → Attack** and **Defense** to record both sides.

## What you’ll see

- **Counters** need 5+ battles and at least 80% wins. Local results come first. Community teams also need wins in two different Sieges. If a tower has no matches, try turning off **Counters · My monsters only**.
- **Build ideas** are based on your battle history, monster box and materials. **Build next** shows up to five suggestions. Open the Summoned Monster Shrine to include stored skill-ups, then re-enter the Siege map to refresh.
- **Top defenses** ranks up to five teams per tower type (4★ and 5★) by win rate. Each team needs at least five wins and appearances in three different Sieges. A defense counts even when the attacking team is hidden. The ranking uses all recorded dates. Offline, the heading tells you if you’re seeing a saved community ranking or local records.
- **Show who attacked whom** gives you the attack counts between guilds in the current three-guild Siege.

Community counters and defense rankings refresh automatically at startup and during Siege. If a newer plugin is available, the SWEX log shows a download link on the first successful sync after startup. Replace the ASAR manually with SWEX closed.

Everyone starts with the same shared pool. Your monster box and local results change which teams you see. Some defenses still have no qualifying counter. Open **Siege Info → Attack** after your battles to help fill those gaps. Check runes and speed before attacking.

## What gets shared

When you enable sharing, the plugin registers your installation with Supabase. Completed attacks contribute both teams. Defense reports contribute only the defending team. Each report includes the result, day and hashed identifiers. The plugin combines the Siege, battle time and player IDs into a single hash on your device so reports from both sides can be matched. Only complete attacks contribute to counters.

Other players see aggregated counters and defense rankings. This plugin keeps profiles, runes, names, original player IDs and raw logs on your device. Keep your local data folder private.

Turn off **Enable & share** to stop the plugin and future uploads. Previously shared battles stay in the pool.

## Beta feedback

[Report an issue](https://github.com/MA78L/siege-helper-community/issues) with your SWEX version, what you clicked and what you expected to see. Please leave out account exports, raw logs, installation keys and player names.

If Siege Helper saves you time, you can [support MA78L on Ko-fi](https://ko-fi.com/ma78l). It’s entirely optional.
