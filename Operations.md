### Versioning
**Format**: A.B.C.D.XXXX

* **A**: This number represents the **VERSION** of the addon. This number will seldom change.
* **B**: This number represents the **MAJOR** release of the addon. Consider changes here to be new features or improvements.
* **C**: This number represents the **MINOR** release of the addon. Consider changes here to be fixes, like squashing bugs.
* **D**: This number represents the **OPERATIONAL** changes of the addon. Operational changes are those that don't directly impact user experience (UX).
* **XXXX**: This number represents the **BUILD** of the addon. The first two digits represent the month of the release. The last two digits represent the day of the release.

### How Data is Stored
```
[6550] = {
	["itemName"] = "Soldier's Wristguards",
	["source"] = "Brack",
	["lootDate"] = "09/06/19",
	["itemRarity"] = 2,
	["key"] = "6550706610111411411111097114100B6C9CD554",
	["itemType"] = "Armor",
	["location"] = "Westfall",
	["sourceIDs"] = {
		[2474] = "09/06/19",
	},
	["itemLink"] = "|cff1eff00|Hitem:6550::::::::54:70::::::|h[Soldier's Wristguards]|h|r",
	["loot_template"] = 6550,
}
```