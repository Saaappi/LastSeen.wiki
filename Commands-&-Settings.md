### Slash Commands
* /ls
* /lastseen

### In-Game Commands
**Remove**:

Usage
> [SLASH_CMD] remove [OPTIONS]

Description
> Removes items from the items database.

Options
> itemID ⁠- INTEGER
> itemLink - STRING

***

**Search**:

Usage
> [SLASH_CMD] search [OPTIONS] QUERY

Description
> Searches the items database based on the specified option and query.

Options
> i ⁠- INTEGER/STRING ⁠- An item's name or ID.  
c ⁠- STRING ⁠- A creature's name.  
q ⁠- INTEGER/STRING ⁠- A quest's name or ID.  
z ⁠- STRING ⁠- A zone's name.

***

**Loot**:

Usage
> [SLASH_CMD] loot

Description
> Enables and disables a faster loot setting.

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
> Debug - Same as normal, but variables are printed during loot operations.  
Normal - This mode will output new and updated items..  
Quiet - No output. SILENCE!