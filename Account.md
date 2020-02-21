* [Account base](#account-base)
* [Block status](#block-status)
* [Blocked accounts](#blocked-accounts)
* [Block user](#block-user)
* [Unblock user](#unblock-user)
* [Favorites](#favorites)
* [Submissions](#submissions)
* [Avatars](#avatars)
* [Avatar](#avatar)

## Account base

Request standard user information. If you need the username for the account that is logged in, it is returned in the request for an access token.

```
from imgur import Imgur

username = 'someImgurUserName'
imgur = Imgur({'client_id': 'cf8c57ca8......'})
user_info = imgur.account_base(username)
print(user_info)
```

## Block status

Determine if the user making the request has blocked a username.

```
from imgur import Imgur

username = 'someImgurUserName'
imgur = Imgur({'client_id': 'cf8c57ca8......'})
block_info = imgur.block_status(username)
print(block_info)
```

## Blocked accounts

List all accounts being blocked.

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
block_info = imgur.blocks()
print(block_info)
```

## Block user

Block a user

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
block_info = imgur.block(username)
print(block_info)
```

## Unblock user

Unblock a user

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
block_info = imgur.unblock(username)
print(block_info)
```

## Favorites

Returns the users favorited images, only accessible if you're logged in as the user.

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
page = 0
sort = 'newest'
favorites = imgur.favorites(page, sort)
print(favorites)
```

## Submissions

Return the images a user has submitted to the gallery.

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
page = 0
submissions = imgur.favorites(username, page)
print(submissions)
```

## Avatars

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
avatars = imgur.avatars()
print(avatars)
```

## Avatar

```
from imgur import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
avatar = imgur.avatar()
print(avatar)
```