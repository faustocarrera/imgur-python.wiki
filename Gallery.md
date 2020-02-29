* [Gallery Tags](#gallery-tags)
* [Gallery Tag Info](#gallery-tag-info)
* [Share with Community (Image)](#share-with-community-image)
* [Share with Community (Album)](#share-with-community-album)

## Gallery Tags

Gets a list of default tags.

```
from imgur_python import Imgur

imgur = Imgur({'client_id': 'cf8c57ca8......'})
tags = imgur.tags()
print(tags)
```

## Gallery Tag Info

Gets metadata about a tag.

```
from imgur_python import Imgur

tag_name = 'someImgurTagName'

imgur = Imgur({'client_id': 'cf8c57ca8......'})
tag_info = imgur.tag_info(tag_name)
print(tag_info)
```

## Share with Community (Image)

Share an Album or Image to the Gallery.

```
from imgur_python import Imgur

image_id = 'someImgurImageId'
title = 'Some cat pictures'
mature = 0
tags = 'funny,cats'

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.gallery_image(image_id, title, mature, tags)
print(response)
```

## Share with Community (Album)

Share an Album or Image to the Gallery.

```
from imgur_python import Imgur

album_id = 'someImgurAlbumId'
title = 'Some cat pictures'
mature = 0
tags = 'funny,cats'

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.gallery_album(album_id, title, mature, tags)
print(response)
```

## Remove from Gallery

Remove an image from the public gallery.

```
from imgur_python import Imgur

gallery_id = 'someImgurGalleryHash'

imgur = Imgur({'client_id': 'cf8c57ca8......'})
response = imgur.gallery_remove(gallery_id)
print(response)
```