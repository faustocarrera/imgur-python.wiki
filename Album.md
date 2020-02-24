* [Albums](#albums)
* [Album](#album)
* [Album Images](#album-images)
* [Album Create](#album-create)
* [Album update](#album-update)
* [Album Delete](#album-delete)

## Albums

Get all the albums associated with the account.

```
from imgur import Imgur

username = 'someImgurUserName'
page = 0
imgur = Imgur({'client_id': 'cf8c57ca8......'})
albums = imgur.albums(username, page)
print(albums)
```

## Album

Get additional information about an album.

```
from imgur import Imgur

album_id = 'someImgurUserName'
imgur = Imgur({'client_id': 'cf8c57ca8......'})
album = imgur.album_get(album_id)
print(album)
```

## Album Images

Get information about an image in an album.

```
from imgur import Imgur

album_id = 'someImgurUserName'
imgur = Imgur({'client_id': 'cf8c57ca8......'})
images = imgur.album_images(album_id)
print(images)
```

## Album create

Create a new album. The privacy level of the album could be public, hidden or secret.

```
from imgur import Imgur

images = ['g38lQAb', 'flF3tuE', 'DZhTxTf', 'qmjQAHV']
title = 'Album title'
description = 'Album description'
privacy = 'hidden'

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.album_create(images, title, description, privacy)
print(response)
```

## Album update

Update the information of an album. The privacy level of the album could be public, hidden or secret.

```
from imgur import Imgur

images = ['g38lQAb', 'flF3tuE', 'DZhTxTf', 'qmjQAHV']
title = 'Album edited title'
description = 'Album edited description'
privacy = 'hidden'

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.album_update(images, title, description, privacy)
print(response)
```

## Album delete

Delete an album with a given deletehash.

```
from imgur import Imgur

delete_hash = 'someDeleteHash'
imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.album_delete(delete_hash)
print(response)
```