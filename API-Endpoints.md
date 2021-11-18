## Hostname 
`newconnection-server.herokuapp.com`

## Authors

**URL** `https://newconnection-server.herokuapp.com/api/v1/authors/`

**Available Methods**\
`GET` - Retrieve all profiles on the server paginated

**Query Parameters**\
`page`: How many pages\
`size`: how big is a page

Response:
```json
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
            "host": "https://newconnection-server.herokuapp.com/",
            "displayName": "Muhammad",
            "url": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
            "github": "",
            "profileImage": "https://avatars.githubusercontent.com/u/83198532?v=4"
        },
        {
            "type": "author",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/f2a3be3c-52f0-410a-9919-8ad576518d07",
            "host": "https://newconnection-server.herokuapp.com/",
            "displayName": "Zi",
            "url": "https://newconnection-server.herokuapp.com/api/v1/author/f2a3be3c-52f0-410a-9919-8ad576518d07",
            "github": "",
            "profileImage": "https://i.imgur.com/7MUSXf9.png"
        }
    ]
}
```

---
## Author

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/`

**Available Methods**\
`GET` - retrieve their profile\
`POST` - update profile

Response:

```json
{
    "type": "author",
    "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
    "host": "https://newconnection-server.herokuapp.com/",
    "displayName": "Dylan1",
    "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
    "github": "",
    "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
}
```

---

## Followers

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/followers`

**Available Methods**\
`GET` -  Get a list of authors who are their followers

Response:

```json
{
    "type": "followers",
    "items": [
        {
            "type": "author",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
            "host": "https://newconnection-server.herokuapp.com/",
            "displayName": "Dylan1",
            "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
            "github": "",
            "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
        }
    ]
}
```
**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/followers`

**Available Methods**\
`GET` - Check if follower (This returns 'True' or 'False')\
`PUT` - Add a follower (must be authenticated)
`DELETE` - Remove a follower

---

## Friend Request

`This allows someone to follow you, so you can send them your posts. This will be sent to the users inbox.`

Format of friend request:

```json
{
    "type": "Follow",      
    "summary":"Dylan1 wants to follow you",
    "actor": {
        "displayName": "Dylan1"
        "github": ""
        "host": "https://newconnection-server.herokuapp.com/"
        "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34"
        "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
        "type": "author"
        "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34"
    },
    "object": {
        "displayName": "Neel",
        "github": "",
        "host": "https://newconnection-server.herokuapp.com/",
        "id": "https://newconnection-server.herokuapp.com/api/v1/author/fc4ee737-3b44-4340-bece-e09868bba257",
        "profileImage": "https://avatars.githubusercontent.com/u/44443467?v=4",
        "type": "author",
        "url": "https://newconnection-server.herokuapp.com/api/v1/author/fc4ee737-3b44-4340-bece-e09868bba257",
    }
}
```
