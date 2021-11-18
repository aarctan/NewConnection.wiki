## Hostname 
newconnection-server.herokuapp.com

## Authors

**GET** `https://newconnection-server.herokuapp.com/api/v1/authors/`

**Query Parameters**\
`page`: How many pages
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
}
```

---

**GET** `/api/v1/courses/`

**Query Parameters**\
`term`: Term ID (e.g. 1770) to get courses for

Response:

```yaml
{
  "objects": [
    <course object 1>,
    <course object 2>,
    ...,
    <course object n>
  ]
}
```

Example: `/api/v1/courses/?term=1770`

---

**GET** `/api/v1/gen-schedules/`

**Query Parameters**\
`term`: Term ID (e.g. 1770) to get courses for\
`courses`: Array of course IDs\
`prefs`: Array indicating the desired preferences for schedule ranking.

The preferences array takes the following form:\
index `0`: Evening classes considered (1) or not (0)\
index `1`: Online classes considered (1) or not (0)\
index `2`: Preferred start time for classes, e.g. `10:00 AM`\
index `3`: Preferred hours of class before a break, e.g. `2`\
index `4`: Number of schedules to display, e.g. `30`

Response:

```yaml
{
  "objects": {
    "aliases": {
      alias_key_1: [
        [
          <class id>,
          <class component>
        ],
        <alias tuple 2>,
        ...,
        <alias tuple n>
      ]
      <alias 2>,
      ...,
      <alias n>
    }
    "schedules": [
      [
        <class object>,
        <class object>,
        ...,
        <class object>
      ],
      <schedule array 2>,
      ...,
      <schedule array n>
    ]
  }
}
```