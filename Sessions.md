## Session Manager
[Class](https://github.com/IvanCraft623/RankSystem/blob/PM4/src/IvanCraft623/RankSystem/session/SessionManager.php) that manage sessions
```php
$sessionmanager = $ranksystem->getSessionManager();
```

### Get a Session
Gets a session through its name.
```php
$session = $sessionmanager->get("IvanCraft236");
```

### Get all Sessions
Get all sessions loaded in cache.
```php
$sessions = $sessionmanager->getAll();
```

## Session
[Class](https://github.com/IvanCraft623/RankSystem/blob/PM4/src/IvanCraft623/RankSystem/rank/Rank.php) that contains the data and administrate a player

### Session Initialization
Because the plugin works asynchronously, it is possible that the player's data has not been loaded at the time of obtaining the session.
RankSystem starts loading the player's data during PreLogin, so it is likely that the data has already been loaded if the player has already conected.

In either case you can use the `onInitialize` function to be sure that what you want is executed once the session is initialized:
```php
$session->onInitialize(function() {
	// do something...
});
```
### Get Ranks
Get the ranks of the session.
```php
$ranks = $session->getRanks();
```
### Give a Rank
Give a rank to the session. 
```php
$session->setRank($rank);
```

Can you provide the time it will expire:
```php
$session->setRank($rank, time() + 60); // rank will expire in a minute
```

### Know if the session has a specific rank
You can provide a `Rank` or `string` argument.
```php
if ($session->hasRank($rank)) {
	// do something...
}
// or
if ($session->hasRank("YouTuber")) {
	// do something...
}
```
### Get Permissions
Get the permissions of the session.
```php
$permissions = $session->getPermissions();
```
### Give a Permission
Give a permission to the session. 
```php
$session->setPermission("example.perm");
```

Can you provide the time it will expire:
```php
$session->setPermission("example.perm", time() + 60); // permission will expire in a minute
```

### Know if the session has a specific permission
You should provide a `string` argument.
```php
if ($session->hasPermission("example.perm")) {
	// do something...
}
```

