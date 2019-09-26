### Slash Commands
Some of these may interfere with other addons. For example /ls interferes with the [LiveStock](https://www.curseforge.com/wow/addons/livestock) addon.
* /ls
* /last
* /lastseen

### In-Game Commands
**Add**:

Example — `/ls add 23909`

Usage
> [SLASH_CMD] add [OPTIONS]

Description
> Adds custom items into the tracking database to be watched.

Options
> itemID ⁠— INTEGER ⁠— The unique identifier for an item. Found on [Wowhead](https://www.wowhead.com/).

***

**Ignore**:

Example — `/ls ignore 20400`

Usage
> [SLASH_CMD] ignore [OPTIONS]

Description
> Adds an item to the ignore database. Once an item has been ignored, LastSeen will discard it at loot time and not add it to the database of items seen. Re-entering this command on an item that is already in the ignore database will remove it from the ignore database.

Options
> itemID ⁠— INTEGER ⁠— The unique identifier for an item. Found on [Wowhead](https://www.wowhead.com/).

***

**Remove**:

Example — `/ls remove 23909`

Usage
> [SLASH_CMD] remove [OPTIONS]

Description
> Removes custom items from the tracking database.

Options
> itemID ⁠— INTEGER ⁠— The unique identifier for an item. Found on [Wowhead](https://www.wowhead.com/).

***

**Search**:

Example — `/ls search z Stratholme`

Usage
> [SLASH_CMD] search [OPTIONS] QUERY

Description
> Searches the seen database based on the specified option. Results are returned to the main chat window.

Options
> i ⁠— INTEGER/STRING ⁠— An item's name or ID. Partial names are allowed.  
c ⁠— STRING ⁠— A creature's name. Partial names are allowed.  
q ⁠— INTEGER/STRING ⁠— A quest's name or ID. Partial names are allowed.  
z ⁠— STRING ⁠— A zone's name. Partial names are allowed.

***

**Location**:

Example — `/ls loc`

Usage
> [SLASH_CMD] loc

Description
> Writes the player's current location to the main chat window.

***

**Loot**:

Example — `/ls loot`

Usage
> [SLASH_CMD] loot

Description
> This command is not yet implemented.

***

**Removed**:

Example — `/ls removed`

Usage
> [SLASH_CMD] removed

Description
> If items have been removed from the player's database automatically, then this command will show you which items were removed by printing them to the main chat window.


### Settings
**Mode**:

Description
> Verbose — Informs the player when items are added, updated, and how many items have been seen at every loot situation.  
Normal — Informs the player when items are added and updated.  
Quiet — Informs the player of absolutely nothing.

***

**Rarity**:

Description
> Set the bare minimum quality that LastSeen should watch for. The color of the text corresponds with the in-game quality of items.

***

**Rare Sound**:

Description
> Select the sound that plays whenever a rare is seen.

***

**Options**:

Description
> Disable Rare Sound — Do not play a sound when a rare is seen.  
Disable All Ignores — LastSeen will no longer ignore items from its internal database or the player-defined database. Any items tracked while this is enabled will be purged if this is disabled.  
Disable Auto Mark — Do not mark rares seen with a skull icon. The sound will still play, however.