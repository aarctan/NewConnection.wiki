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

---
## Post

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/posts/{POST_ID}`

**Available Methods**\
`GET` - Get the public post\
`POST` - update the post (must be authenticated)\
`DELETE` - Remove the post\

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/posts/`

**Available Methods**\
`GET` - Get recent posts of author (paginated)\
`POST` - Create a new post with a generated post_id\

**Query Parameters**\
`page`: How many pages\
`size`: how big is a page

Response:

```json
[
    {
        "type": "post",
        "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34/posts/5d866d62-3d19-4c3d-ac63-2bed578e5da2",
        "contentType": "text/plain",
        "content": "Nothing much",
        "author": {
            "type": "author",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
            "host": "https://newconnection-server.herokuapp.com/",
            "displayName": "Dylan1",
            "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
            "github": "",
            "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
        },
        "title": "Hello World",
        "description": ":)",
        "source": "newconnection-server.herokuapp.com",
        "origin": "newconnection-server.herokuapp.com",
        "published": "2021-11-18T02:53:29.234945Z"
    },
    {
        "type": "post",
        "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34/posts/20befe51-a631-4be2-b21b-75498cce4788",
        "contentType": "text/plain",
        "content": "Doing documentation!",
        "author": {
            "type": "author",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
            "host": "https://newconnection-server.herokuapp.com/",
            "displayName": "Dylan1",
            "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
            "github": "",
            "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
        },
        "title": "Hello World 2",
        "description": "(:",
        "source": "newconnection-server.herokuapp.com",
        "origin": "newconnection-server.herokuapp.com",
        "published": "2021-11-18T02:54:12.674870Z"
    }
]
```

## Comments

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/posts/{POST_ID}/comments`

**Available Methods**\
`GET` - Get comments of the post\
`POST` - Add a comment to the post

**Query Parameters**\
`page`: How many pages\
`size`: how big is a page

Response:

```json
{
    "type": "comments",
    "comments": [
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
                "host": "https://newconnection-server.herokuapp.com/",
                "displayName": "Dylan1",
                "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
                "github": "",
                "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
            },
            "comment": "not much",
            "contentType": "text/markdown",
            "published": "2021-11-08T19:41:28.289786Z",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34/posts/5df84d8f-d559-4000-8ede-6fe2debecbfe/comments/28324e52-46f1-440f-8523-fa126249a639"
        }
    ]
}
```

---

## Likes

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/inbox/`

**Available Methods**\
* `POST` - Send a like object to {AUTHOR_ID}\

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/posts/{POST_ID}/likes/`

**Available Methods**\
* `GET` - Get a list of likes from author others on the author_ids post\

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/posts/{POST_ID}/comments/{COMMENT_ID}/likes/`

**Available Methods**\
* `GET` - Get a list of likes from a comment on a specific post\

Example like object:

```json
    {
        "context": "https://www.w3.org/ns/activitystreams",
        "summary": "Muhammad likes your post",
        "type": "Like",
        "author": {
            "type": "author",
            "id": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
            "host": "https://newconnection-server.herokuapp.com/",
            "displayName": "Muhammad",
            "url": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
            "github": "",
            "profileImage": "https://avatars.githubusercontent.com/u/83198532?v=4"
        },
        "object": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e/posts/5df84d8f-d559-4000-8ede-6fe2debecbfe"
    }
```
---

## Liked

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/liked/`

**Available Methods**\
* `GET` - Get list of what public things the author liked (list of likes originating from this author)\

Example liked object:

```json
{
    "type": "liked",
    "items": [
        {
            "context": "https://www.w3.org/ns/activitystreams",
            "summary": "Dylan1 likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
                "host": "https://newconnection-server.herokuapp.com/",
                "displayName": "Dylan1",
                "url": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
                "github": "",
                "profileImage": "https://avatars.githubusercontent.com/u/69830467?v=4"
            },
            "object": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34/posts/5df84d8f-d559-4000-8ede-6fe2debecbfe"
        }
    ]
}
```
---

## Inbox

**URL** `https://newconnection-server.herokuapp.com/api/v1/author/{AUTHOR_ID}/inbox/`

**Available Methods**\
* `GET` - If authenticated, get the list of posts sent to the {AUTHOR_ID}\
* `POST` - Send a post to the author. A post can either be a 'post', 'follow' or 'like'\
* `DELETE` - clear the inbox

**Query Parameters**\
`page`: How many pages\
`size`: how big is a page


Response:

```json
{
    "type": "inbox",
    "author": "https://newconnection-server.herokuapp.com/api/v1/author/1802a2d2-4fb8-4ddc-a0cf-9594d4f17c34",
    "items":[
        {
            "type": "Follow",
            "summary": "Muhammad wants to follow you",
            "actor": {
                "type": "author",
                "id": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
                "host": "https://newconnection-server.herokuapp.com/",
                "displayName": "Muhammad",
                "url": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
                "github": "",
                "profileImage": "https://avatars.githubusercontent.com/u/83198532?v=4"
              },
           "object": {
                "type": "author",
                "id": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
                "host": "https://newconnection-server.herokuapp.com/",
                "displayName": "Muhammad",
                "url": "https://newconnection-server.herokuapp.com/api/v1/author/af215541-39cf-4b36-ab55-c04360116a3e",
                "github": "",
                "profileImage": "https://avatars.githubusercontent.com/u/83198532?v=4"
             }
        }
}