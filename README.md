# Siege Helper Community

Open a Siege tower in Summoners War to see counters and win rates in the Summoners War Exporter (SWEX) log. Every matchup comes from recorded battles.

**[Download the SWEX plugin · Beta 1](https://github.com/MA78L/siege-helper-community/releases/download/v0.1.0-beta.1/siege-helper-community.asar)** · 52.4 MiB

## Getting started

1. Close SWEX and put `siege-helper-community.asar` in `Summoners War Exporter Files/plugins`.
2. Open **Settings → Plugins → SiegeHelperCommunity**. Check **Enabled** and **I agree…** to join. **Optional** adds past attacks once from SWGT Logger files across all accounts and guilds in your SWEX folder.
3. Enable **ProfileExport** for the default **My monsters only** filter. Start the SWEX proxy and the game. Open a tower for counters and **Siege Info → Attack** to record guild attacks.

## How it works

- **Counters** use local and community results. Defaults are 5+ battles and at least 80% wins. Shared counters also need wins in two different Sieges.
- **Build ideas** use your local battle records, monster box and materials.
- **Top defenses** ranks teams from your guild’s attacks and your own guild’s tower stats, using your local records.
- **Attack breakdown** shows who attacked whom in the current three-guild Siege.

### What gets shared

Sharing helps other testers find counters and improves the plugin. After you agree, the plugin registers your installation and sends new guild attacks to Supabase. Each record contains the teams, result, day and hashed battle and Siege IDs. Only aggregated counters go to other players. The optional history import shares the same fields. Profiles, runes, names and raw logs stay local to this plugin. Disabling sharing stops future uploads. Previously shared battles stay in the pool.
