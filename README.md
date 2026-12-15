# Siege Helper Community

Open a Siege tower in Summoners War to see counters and win rates in the Summoners War Exporter (SWEX) log. Every matchup comes from recorded battles.

**Enable & share** helps other testers find counters and improves the plugin. Switching it on shares new guild attacks and imports past attacks once from SWGT Logger files for **all accounts and guilds in your SWEX folder**. [What gets shared](#what-gets-shared)

**[Download the SWEX plugin · Beta](https://github.com/MA78L/siege-helper-community/releases/download/beta/siege-helper-community.asar)** · 52.4 MiB

## Getting started

1. Close SWEX. Put `siege-helper-community.asar` in `Summoners War Exporter Files/plugins`. Replace the previous file if you’re updating.
2. Open SWEX and go to **Settings → Plugins → SiegeHelperCommunity**. Turn on **Enable & share**, even if you used the previous build. Hover over any setting for help.
3. Enable **ProfileExport** for the default **My monsters only** filter. Start the SWEX proxy and the game. Open a tower for counters and **Siege Info → Attack** to record guild attacks.

## What you’ll see

- **Counters** need 5+ battles and at least 80% wins. Local results come first. Community teams also need wins in two different Sieges. If a tower has no matches, try turning off **Counters · My monsters only**.
- **Build ideas** use your local battle records, monster box and materials.
- **Top defenses** shows the best defense win rates across all complete attacks shared by the community. Each failed attack counts as a defense win. You’ll see up to five teams per tower type (4★ and 5★) with at least five defense wins each. The ranking uses all recorded dates. Offline, the heading tells you if you’re seeing a saved community ranking or local records.
- **Show who attacked whom** gives you the attack counts between guilds in the current three-guild Siege.

Community counters and defense rankings refresh automatically at startup and during Siege. If a newer plugin is available, the SWEX log shows a download link on the first successful sync after startup. Replace the ASAR manually with SWEX closed.

## What gets shared

When you enable sharing, the plugin registers your installation with Supabase. Each completed attack contributes both teams, the result, the day and hashed battle and Siege IDs. Other players see aggregated counters and defense rankings. This plugin keeps profiles, runes, names and raw logs on your device. Keep your local data folder private.

Turn off **Enable & share** to stop the plugin and future uploads. Previously shared battles stay in the pool.
