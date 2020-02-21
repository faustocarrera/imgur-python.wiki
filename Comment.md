* [Comments](#comments)

# Comments

Return the comments the user has created

```
from imgur import Imgur

username = 'someImgurUserName'
imgur = Imgur({'client_id': 'cf8c57ca8......'})
comments = imgur.comments(username)
print(comments)
```