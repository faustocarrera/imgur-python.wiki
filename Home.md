Welcome to the imgur-python wiki!
=================================

The original imgurpython project is no longer supported, so, I decided to create my own python client for the [Imgur API](https://apidocs.imgur.com/?version=latest).

__Disclaimer:__ This is a work in progress. In this first version, I'm not gonna implement all the API calls, only the necessary ones to interact with imgur and be able to create albums, upload images and share them on the site.

## API credentials

You must [register your client](https://api.imgur.com/oauth2/addclient) with the Imgur API, and provide the Client-ID to make any request to the API. If you want to perform actions on accounts, the user will have to authorize your application through OAuth2.

Each client must register their application and receive the `client_id` and `client_secret`.

More info about the API usage [https://apidocs.imgur.com/?version=latest#intro](https://apidocs.imgur.com/?version=latest#intro).

## API client

* [Configuration object](Config)
* [Authorize](Authorize)
    - Get authorize URL
    - Generate access token
* [Account](Account)
    - Account Base
    - Block Status
    - Blocks
    - Block
    - Unblock
    - Favorites
    - Submissions
    - Available Avatars (Authed)
    - Avatar (Authed)
    - Settings
    - Change Account Settings
* [Comment](Comment)
    - Comments
* [Image](Image)
    - Images

## Roadmap

* Comment
    - Comment
    - Comment Creation
    - Comment Deletion
    - Replies
    - Reply Creation
    - Vote
    - Report
* Album
	- Albums (Authed) [account]
    - Album
    - Album Images
    - Album Creation (Authed)
    - Update Album (Authed)
    - Album Deletion (Authed)
    - Favorite Album
    - Add Images to an Album (Authed)
    - Remove Images from an Album (Authed)
* Image
    - Images [account]
    - Image
    - Image Upload
    - Image Deletion (Authed)
    - Update Image Information (Authed)
    - Favorite an Image
* Gallery
	- Gallery Tags
	- Gallery Tag Info 
    - Follow Tag [account]
    - Unfollow tag [account]
    - Share with Community (Image)
    - Share with Community (Album)
