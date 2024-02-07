The bot has various commands that can be used in the chat. Below is a list of available commands and their usage:

## General Commands

- `!help` or `!command`: Display the available commands and their usage.

## Loot Commands

- `!kc`: Counts of each source in the loot tracker.
- `!kc <sourceName>`: Count for a specific source.
- `!loot`: Total loot gained. Only shows items permitted in `src\commands\loot-tracker\permitted-obj.js`.
- `!loot <query>`: Loot information for a specific query. Query can either be `objectId` (item ID), or `sourceName`.
- `!lootall <sourceName>`: Counts for every loot drop at a specific monster.
- `!last <objectName>`: Display the last recorded loot for a specific object name.
- `!realkc`: Estimated counts for Hill Giant, Moss Giant, Obor, and Bryophyta.
- `!streamloot`: Loot gained since stream start.
- `!streamkc`: Counts gained since stream start.
- `!todayloot`: Loot gained in the last 24 hours.
- `!todaykc`: Counts gained in the last 24 hours.
- `!lootprogress <unixTime>`: Loot gained since the specified Unix timestamp. If the specified Unix timestamp is lower than 1 year then it shows the loot gained from `seconds_ago`.
- `!kcprogress <unixTime>`: Counts gained since the specified Unix timestamp. If the specified Unix timestamp is lower than 1 year then it shows the counts gained from `seconds_ago`.
- `!xpprogress <unixTime>`: XP gained since the specified Unix timestamp. If the specified Unix timestamp is lower than 1 year then it shows the XP gained from `seconds_ago. This command estimates Combat XP gained based on count.