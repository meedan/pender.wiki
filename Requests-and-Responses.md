# GET /api/about

Use this method in order to get the archivers enabled on this application

**Parameters**

**Response**

200: Information about the application
```json
{
  "type": "about",
  "data": {
    "name": "Keep",
    "version": "v0.68.0",
    "archivers": [
      {
        "key": "archive_org",
        "label": "Archive.org"
      }
    ]
  }
}
```

401: Access denied
```json
{
  "type": "error",
  "data": {
    "message": "Unauthorized",
    "code": 1
  }
}
```

# GET /api/medias.format

Get parseable data for a given URL, that can be a post or a profile, from different providers. `format` can be one of the following, see responses below:
- `html`
- `js`
- `json`

**Parameters**

* `url`: URL to be parsed/rendered _(required)_
* `refresh`: boolean to indicate that Pender should re-fetch and re-parse the URL if it already exists in its cache _(optional)_
* `archivers`: list of archivers to target. Possible values:
  * empty: the URL will be archived in all available archivers
  * `none`: the URL will not be archived
  * string with a list of archives separated by commas: the URL will be archived only on specified archivers

**Request Example**
```bash
curl \
-H 'X-Pender-Token: <your_token>' \
-H 'Content-type: application/json' \
http://localhost:3200/api/medias.json?url=<your_url>&refresh=1
```

**Response**

**HTML**

A card-representation of the URL, like the ones below:

![YouTube](screenshots/youtube.png?raw=true "YouTube")
![Facebook](screenshots/facebook.png?raw=true "Facebook")
![Twitter](screenshots/twitter.png?raw=true "Twitter")

**JavaScript**

An embed code for the item, which should be called this way:

```html
<script src="http://pender.host/api/medias.js?url=https%3A%2F%2Fwww.youtube.com%2Fchannel%2FUCEWHPFNilsT0IfQfutVzsag"></script>
```

**JSON**

200: Parsed data
```json
{
  "type": "media",
  "data": {
    "url": "https://www.youtube.com/user/MeedanTube",
    "provider": "youtube",
    "type": "profile",
    "title": "MeedanTube",
    "description": "",
    "published_at": "2009-03-06T00:44:31.000Z",
    "picture": "https://yt3.ggpht.com/-MPd3Hrn0msk/AAAAAAAAAAI/AAAAAAAAAAA/I1ftnn68v8U/s88-c-k-no/photo.jpg",
    "username": "MeedanTube",
    "author_url": "https://www.youtube.com/user/MeedanTube",
    "author_name": "MeedanTube",
    "raw": {
      "metatags": [],
      "oembed": {},
      "api": {}
    },
    "schema": {},
    "html": "",
    "embed_tag": "<embed_tag>"
  }
}
```

400: URL not provided
```json
{
  "type": "error",
  "data": {
    "message": "Parameters missing",
    "code": 2
  }
}
```

401: Access denied
```json
{
  "type": "error",
  "data": {
    "message": "Unauthorized",
    "code": 1
  }
}
```

408: Timeout
```json
{
  "type": "error",
  "data": {
    "message": "Timeout",
    "code": 10
  }
}
```

429: API limit reached
```json
{
  "type": "error",
  "data": {
    "message": 354, // Waiting time in seconds
    "code": 11
  }
}
```

409: Conflict
```json
{
  "type": "error",
  "data": {
    "message": "This URL is already being processed. Please try again in a few seconds.",
    "code": 9
  }
}
```

# POST /api/medias

Create background jobs to parse each URL and notify the caller with the result

**Parameters**

* `url`: URL(s) to be parsed. Can be an array of URLs, a single URL or a list of URLs separated by a commas
 _(required)_
* `refresh`: Force a refresh from the URL instead of the cache. Will be applied to all URLs
* `archivers`: List of archivers to target. Can be empty, `none` or a list of archives separated by commas. Will be applied to all URLs

**Response**

200: Enqueued URLs
```json
{
  "type": "success",
  "data": {
    "enqueued": [
      "https://www.youtube.com/user/MeedanTube",
      "https://twitter.com/meedan"
    ],
    "failed": [

    ]
  }
}
```

401: Access denied
```json
{
  "type": "error",
  "data": {
    "message": "Unauthorized",
    "code": 1
  }
}
```

# DELETE|PURGE /api/medias

Clears the cache for the URL(s) passed as parameter.

**Parameters**

* `url`: URL(s) to be deleted, either as an array or a string with one URL or multiple URLs separated by a space  _(required)_

**Response**

200: Success
```json
{
  "type": "success",
}
```

401: Access denied
```json
{
  "type": "error",
  "data": {
    "message": "Unauthorized",
    "code": 1
  }
}
```
