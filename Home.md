Welcome to the imgur-python wiki!
=================================

The original imgurpython project is no longer supported, so, I decided to create my own python client for the [Imgur API](https://apidocs.imgur.com/?version=latest).

Disclaimer: This is a work in progress

## API credentials

You must [register your client](https://api.imgur.com/oauth2/addclient) with the Imgur API, and provide the Client-ID to make any request to the API. If you want to perform actions on accounts, the user will have to authorize your application through OAuth2.

Each client must register their application and receive the `client_id` and `client_secret`.

More info about the API usage [https://apidocs.imgur.com/?version=latest#intro](https://apidocs.imgur.com/?version=latest#intro).

## API client

* [Configuration object](Config.md)
* [Authorize](Authorize.md)