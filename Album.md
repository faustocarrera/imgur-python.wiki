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

Create a new album.

```
from imgur import Imgur

data = {
    'ids[]': 'The image ids that you want to be included in the album.',
    'deletehashes[]': 'The deletehashes of the images that you want to be included in the album.',
    'title': 'The title of the album',
    'description': 'The description of the album',
    'privacy': 'Sets the privacy level of the album. Values are : public | hidden | secret. Defaults to user's privacy settings for logged in users.',
    'layout': 'deprecated) Sets the layout to display the album. Values are : blog | grid | horizontal | vertical',
    'cover': 'The ID of an image that you want to be the cover of the album'
}

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.album_create(data)
print(response)
```

## Album update

Update the information of an album.

```
from imgur import Imgur

data = {
    'ids[]': 'The image ids that you want to be included in the album.',
    'deletehashes[]': 'The deletehashes of the images that you want to be included in the album.',
    'title': 'The title of the album',
    'description': 'The description of the album',
    'privacy': 'Sets the privacy level of the album. Values are : public | hidden | secret. Defaults to user's privacy settings for logged in users.',
    'layout': 'deprecated) Sets the layout to display the album. Values are : blog | grid | horizontal | vertical',
    'cover': 'The ID of an image that you want to be the cover of the album'
}

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.album_update(data)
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