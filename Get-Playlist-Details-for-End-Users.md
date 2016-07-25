### GET /api/v1/member/playlists/:id

The end user can only get the playlist details which are authorized. Otherwise, the response will be a `unauthorized resource` error.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The playlist id | true |  |


### Response Fields

Name : id
Description : playlist id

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

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjYxLCJleHAiOjE0Njg5ODYwODl9.gUPUX_73jSJ05HfxAp1x3w0dfv7LRssHuj61TlspJHo
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/member/playlists/kLYoUzmR?page=1&amp;per_page=5</pre>

#### Query Parameters

<pre>page: 1
per_page: 5</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 358
ETag: W/&quot;be364d3a96e1ef0894c693fbc3122009&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 9301971b-86f4-4f84-b088-f1f7f9b28566
X-Runtime: 0.010694</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": "kLYoUzmR",
  "title": "video title4",
  "synopsis": "Optio quo magni dicta necessitatibus ratione sit.",
  "videos_count": 0,
  "thumbnail_urls": null,
  "poster_url": null,
  "embed_url": "https://app-staging.straas.net/straas-dev-33/playlists/kLYoUzmR",
  "user": null,
  "ad_tag": null,
  "ad_play_mode": "once",
  "created_at": "2016-07-19T03:41:29Z",
  "updated_at": "2016-07-19T03:41:29Z"
}</pre>
