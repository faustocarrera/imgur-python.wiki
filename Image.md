* [Images](#images)

## Images

Return all of the images associated with the account. You can page through the images by setting the page, this defaults to 0.

```
from imgur import Imgur

username = 'someImgurUserName'
page = 0
imgur = Imgur({'client_id': 'cf8c57ca8......'})
images = imgur.images(username, page)
print(images)
```