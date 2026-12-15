# Siege Helper Community

**[Download the SWEX plugin · Beta 1](https://github.com/MA78L/siege-helper-community/releases/download/v0.1.0-beta.1/siege-helper-community.asar)** · 52.4 MiB · [Deutsche Anleitung](#deutsch)

Open a Siege tower in Summoners War to see which teams have beaten each defense and how often they won. Results appear in your Summoners War Exporter (SWEX) log. The plugin uses recorded battles only. Rune quality, speed tuning and what players knew before attacking can affect win rates.

## Getting started

1. Close SWEX. Download **siege-helper-community.asar** above and put the file in `Summoners War Exporter Files/plugins`. You only need the ASAR.
2. Start SWEX and open **Settings → Plugins → SiegeHelperCommunity**. Turn on **Enabled** and review **I agree…**. The plugin requires your consent to register automatically and share new guild attacks. Leave **Optional** off for your first test.
3. Look for **Community · … counters available** in the SWEX log. For the default **My monsters only** filter, enable **ProfileExport** before starting the game.
4. Start the SWEX proxy and the game as usual. Open a Siege tower to check counters. Open **Siege Info → Attack** to capture your guild’s attacks.

No recommendation? Some defenses have too few recorded battles. You can uncheck **Counters · My monsters only** to see whether your box is filtering out a team. Community results require at least five battles, an 80% win rate and wins in two or more Sieges.

### What gets shared

After you agree, the plugin creates a local installation key and sends complete guild attacks to the shared Supabase database. Each record contains the two teams, result, day and hashed battle and Siege IDs. Other users see aggregate counters. Profiles, runes, player names and raw logs stay on your device.

**Optional** imports past attacks once from SWGT Logger files for **all accounts and guilds** in your SWEX output folder. Known battles count once. Turning off consent stops future syncing. Previously submitted records stay in the pool. Keep your local plugin data folder private.

## Deutsch

1. Schließe SWEX. Lade oben **siege-helper-community.asar** herunter und kopiere die Datei in `Summoners War Exporter Files/plugins`. Du brauchst nur die ASAR.
2. Öffne in SWEX **Settings → Plugins → SiegeHelperCommunity**. Entferne für Deutsch den Haken bei **English**. Aktiviere das Plugin und lies **Ich stimme …**. Für die Nutzung musst du der automatischen Registrierung und dem Teilen neuer Gildenangriffe zustimmen. Lass **Optional** beim ersten Test aus.
3. Warte im SWEX-Log auf **Community · … Konter verfügbar**. Für den voreingestellten Filter **Nur meine Monster** aktiviere vor dem Spielstart **ProfileExport**.
4. Starte wie gewohnt den SWEX-Proxy und das Spiel. Öffne einen Siege-Turm für Konter und **Belagerungskampf-Info → Angriff**, um die Kämpfe deiner Gilde zu erfassen.

Fehlen Konter, deaktiviere testweise **Konter · Nur meine Monster**. Für manche Defenses fehlen noch Daten. Community-Konter brauchen mindestens fünf Kämpfe, 80 % Siegquote und Siege in mindestens zwei Belagerungen. Runen, Zugreihenfolge und Vorwissen können die Quote beeinflussen.

### Welche Daten werden geteilt?

Nach deiner Zustimmung erstellt das Plugin einen lokalen Installationsschlüssel und sendet vollständige Gildenangriffe an die gemeinsame Supabase-Datenbank. Jeder Eintrag enthält beide Teams, Ergebnis, Tag und gehashte Kampf- und Belagerungs-IDs. Andere Nutzer sehen zusammengefasste Konter. Profile, Runen, Spielernamen und Rohdateien bleiben auf deinem Gerät.

**Optional** übernimmt einmalig frühere Angriffe aus SWGT-Logger-Dateien **aller Accounts und Gilden** im SWEX-Ausgabeordner. Bekannte Kämpfe zählen nur einmal. Entfernst du die Zustimmung, stoppt der Abgleich. Bereits geteilte Kämpfe bleiben im Pool. Behalte den lokalen Datenordner des Plugins für dich.
