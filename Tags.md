## Tags Manager
[Class](https://github.com/IvanCraft623/RankSystem/blob/PM4/src/IvanCraft623/RankSystem/tag/TagManager.php) that manage tags
```php
$tagmanager = $ranksystem->getTagManager();
```

### Get a Tag
Gets a tag through its id.
```php
$tag = $tagmanager->getTag("{chat_ranks_prefix}");
```
### Get all Tags
Get all registered tags.
```php
$tag = $tagmanager->getTag();
```

### Register a Custom Tag
With this, users will be able to use the tag to configure the format of their chat or nametag.

Import:
```php
use IvanCraft623\RankSystem\tag\Tag;
```
Register
```php
$tagmanager->registerTag(new Tag("test", static function(Session $session) : string {
	return "Hello, {$session->getName()}!";
}));
```
Note that you should not write curly brackets `{}`