Welcome to the imgur-python wiki!
=================================

The original imgurpython project is no longer supported, so, I decided to create my own python client for the [Imgur API](https://apidocs.imgur.com/?version=latest).

Disclaimer: This is a work in progress

## API credentials

You must [register your client](https://api.imgur.com/oauth2/addclient) with the Imgur API, and provide the Client-ID to make any request to the API. If you want to perform actions on accounts, the user will have to authorize your application through OAuth2.

Each client must register their application and receive the `client_id` and `client_secret`.

More info about the API usage [https://apidocs.imgur.com/?version=latest#intro](https://apidocs.imgur.com/?version=latest#intro).

## API client

* [Configuration object](Config)
* [Authorize](Authorize)
* [Account](Account)

## Implemented methods

* Auth
    - Get authorize URL
    - Generate access token
* Account
    - Account Base
    - Account Block Status
    - Account Blocks

## ToDo

* Account
    - Account Block Create
    - Account Block Delete
    - Account Images
    - Account Gallery Favorites
    - Account Favorites
    - Account Submissions
    - Account Available Avatars (Un-authed / Authed)
    - Account Avatar (Authed)
    - Account Settings
    - Change Account Settings
    - Account Gallery Profile
    - Verify User's E-mail
    - Send Verification E-mail
    - Albums (Un-Authed / Authed)
    - Album
    - Album IDs (Un-Authed / Authed)
    - Album Count (Un-Authed / Authed)
    - Album Deletion
    - Comments
    - Comment
    - Comment IDs
    - Comment Count
    - Comment Deletion
    - Images
    - Image
    - Image IDs
    - Image Count
    - Image Deletion
    - Replies
    - Follow Tag
    - Unfollow tag
    - Account Delete (me)
* Comment
    - Comment
    - Comment Creation
    - Comment Deletion
    - Replies
    - Reply Creation
    - Vote
    - Report
    - Album
    - Album Images
    - Album Image
    - Album Creation (Un-Authed / Authed)
    - Update Album (Un-Authed / Authed)
    - Album Deletion (Un-Authed)
    - Album Deletion (Authed)
    - Favorite Album
    - Set Album Images (Un-Authed)
    - Set Album Images (Authed)
    - Add Images to an Album (Un-Authed)
    - Add Images to an Album (Authed)
    - Remove Images from an Album (Un-Authed)
    - Remove Images from an Album (Authed)
* Gallery
    - Gallery
    - Subreddit Galleries
    - Subreddit Image
    - Gallery Tag
    - Gallery Tags
    - Gallery Tag Info
    - Gallery Item Tags
    - Update Gallery Item Tags
    - Gallery Search
    - Random Gallery Images
    - Share with Community (Image)
    - Share with Community (Album)
    - Remove from Gallery
    - Gallery Album
    - Gallery Image
    - Album / Image Reporting
    - Album / Image Votes
    - Album / Image Voting
    - Album / Image Comments
    - Album / Image Comment
    - Album / Image Comment Creation
* Image
    - Image
    - Image Upload
    - Image Deletion (Un-Authed)
    - Image Deletion (Authed)
    - Update Image Information (Un-Authed)
    - Update Image Information (Authed)
    - Favorite an Image
