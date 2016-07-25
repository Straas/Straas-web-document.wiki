### GET /api/v1/account/playlists/:id

Get the playlist details

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The playlist id | true |  |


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

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjU3LCJleHAiOjE0Njg5ODYwODh9.s08RxWAhHRRbLytyAhE6asb6g1Nae7jqeUrUi8Stitc
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/playlists/beFjySsq?page=1&amp;per_page=5</pre>

#### Query Parameters

<pre>page: 1
per_page: 5</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 371
ETag: W/&quot;be05c349bc3e9fec8a31365a407fe52b&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: c3256a57-8370-4782-84bf-d2b3cc3e9edd
X-Runtime: 0.011049</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": "beFjySsq",
  "account_id": "straas-dev-16",
  "title": "video title2",
  "synopsis": "Voluptatem quos vitae et dolorum.",
  "videos_count": 0,
  "thumbnail_urls": null,
  "poster_url": null,
  "embed_url": "https://app-staging.straas.net/straas-dev-16/playlists/beFjySsq",
  "user": null,
  "ad_tag": null,
  "ad_play_mode": "once",
  "created_at": "2016-07-19T03:41:28Z",
  "updated_at": "2016-07-19T03:41:28Z"
}</pre>
