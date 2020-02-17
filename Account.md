* [Account base](#account-base)
* [Block status](#block-status)
* [Blocked accounts](#blocked-accounts)
* [Block user](#block-user)
* [Unblock user](#unblock-user)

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