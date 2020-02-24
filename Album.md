* [Albums](#albums)
* [Album](#album)
* [Album Images](#album-images)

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