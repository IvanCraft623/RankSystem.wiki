## Rank Manager
[Class](https://github.com/IvanCraft623/RankSystem/blob/PM4/src/IvanCraft623/RankSystem/rank/RankManager.php) that manage ranks
```php
$rankmanager = $ranksystem->getRankManager();
```

### Rank
[Class](https://github.com/IvanCraft623/RankSystem/blob/PM4/src/IvanCraft623/RankSystem/rank/Rank.php) that contains the data of a rank

### Get a Rank
Gets a rank through its name.
```php
$rank = $rankmanager->getRank("Admin");
```

### Default rank
This rank is the one that players will have by default in case they have not been assigned any.

```php
$defaultrank = $rankmanager->getDefault();
```
You can set the default rank:
```php
$rankmanager->setDefault($rank);
```

### Create a Rank
```php
$rankmanager->create("YouTuber", // Rank name
	[
		"prefix" => "§8[§cYou§fTuber§8] ", // NameTag prefix
		"nameColor" => "§e" // NameTag name color
	],
	[
		"prefix" => "§8[§cYou§fTuber§8] ", // Chat prefix
		"nameColor" => "§e" // Chat name color
		"chatFormat" => "§8: §7" // Chat format
	],
	["example.perm"] // permissions
);
```

### Delete a Rank
You can provide the rank name or the object.
```php
$rankmanager->delete("YouTuber");
// or
$rankmanager->delete($rank);
```