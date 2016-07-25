### GET /api/v1/account/playlists

Get playlists.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch | false |  |
| per_page | Number of results to return per page | false |  |


### Response Fields

Name : id
Description : playlist id

Name : account_id
Description : 

Name : title
Description : 

Name : synopsis
Description : 

Name : videos_count
Description : videos count

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : poster_url
Description : 

Name : embed_url
Description : 

Name : user
Description : user item

Name : id
Description : ad tag id

Name : name
Description : 

Name : url
Description : 

Name : default
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

Name : ad_play_mode
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjU2LCJleHAiOjE0Njg5ODYwODh9.VaXQ6lp6EROqqUImjGbj5R62OHH-YXl2v2hxmVJUt_E
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/playlists?page=1&amp;per_page=5</pre>

#### Query Parameters

<pre>page: 1
per_page: 5</pre>

### Response

#### Headers

<pre>Total: 1
Per-Page: 5
Content-Type: application/json
Content-Length: 382
ETag: W/&quot;c913c17885cc90150b5658f2b419fa13&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 86fbc0fe-f13a-4881-9261-f0dfe2b4a917
X-Runtime: 0.076671</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": "BvDvzuxH",
    "account_id": "straas-dev-14",
    "title": "video title1",
    "synopsis": "Voluptatibus assumenda qui et dignissimos.",
    "videos_count": 0,
    "thumbnail_urls": null,
    "poster_url": null,
    "embed_url": "https://app-staging.straas.net/straas-dev-14/playlists/BvDvzuxH",
    "user": null,
    "ad_tag": null,
    "ad_play_mode": "once",
    "created_at": "2016-07-19T03:41:28Z",
    "updated_at": "2016-07-19T03:41:28Z"
  }
]</pre>
