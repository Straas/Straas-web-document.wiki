### GET /api/v1/account/videos/:id

Get the video details.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The video id | true |  |


### Response Fields

Name : id
Description : video id

Name : account_id
Description : 

Name : title
Description : 

Name : synopsis
Description : 

Name : listed
Description : 

Name : available
Description : 

Name : accomplished
Description : 

Name : duration
Description : 

Name : resolution
Description : 

Name : embed_url
Description : 

Name : id
Description : 

Name : author
Description : 

Name : location
Description : 

Name : language
Description : 

Name : video_id
Description : 

Name : updated_at
Description : 

Name : poster_url
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : source
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : id
Description : 

Name : custom
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : pre
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : mid
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : post
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : poster_type
Description : Thumbnail set poster type

Name : thumbnail_urls
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : update_at
Description : Thumbnail set update at

Name : id
Description : Category id

Name : default
Description : 

Name : name
Description : 

Name : description
Description : 

Name : videos_count
Description : 

Name : parent_id
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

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

Name : user
Description : user item

Name : id
Description : tag id

Name : name
Description : 

Name : description
Description : 

Name : taggings_count
Description : 

Name : statistic_summary
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjU5LCJleHAiOjE0Njg5ODYwODh9.Jxdbl6fBtkzBwAHUL7t-tZzlL-ZYfxBtAeyTuuOU5pg
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/videos/MaRRu56A</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 1245
ETag: W/&quot;2bc4fca58fcc8276e0124be2d137db7a&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 640f1767-a51a-4fe3-b401-2c18f43169b7
X-Runtime: 0.044587</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": "MaRRu56A",
  "account_id": "straas-dev-19",
  "title": "Accusantium eos et quasi voluptatem necessitatibus.",
  "synopsis": "Voluptates a esse qui.",
  "public": true,
  "accomplished": true,
  "duration": 9340521,
  "resolution": "_1080p",
  "privacy": "PUBLIC",
  "available": true,
  "available_from": null,
  "available_till": null,
  "stream_url": "http://example.com/test.m3u8",
  "metadata": {
    "id": 10,
    "author": null,
    "location": null,
    "language": null,
    "video_id": "MaRRu56A",
    "updated_at": "2016-07-19T03:41:28Z"
  },
  "poster_url": null,
  "thumbnail_urls": null,
  "download_urls": {
    "source": "gs://straasio-vod-raw-staging-as/straas-dev-19/201607190341_MaRRu56A"
  },
  "embed_url": "https://app-staging.straas.net/straas-dev-19/videos/MaRRu56A",
  "thumbnail_set": null,
  "category": {
    "id": 185,
    "default": true,
    "name": "未分類",
    "description": "預設分類",
    "videos_count": 0,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:28Z",
    "updated_at": "2016-07-19T03:41:28Z"
  },
  "ad_tag": {
    "id": 24,
    "name": "ad-tag-4",
    "url": "http://hagenes.io/kellie",
    "default": false,
    "created_at": "2016-07-19T03:41:28Z",
    "updated_at": "2016-07-19T03:41:28Z"
  },
  "user": null,
  "tags": [

  ],
  "statistic_summary": null,
  "live_id": null,
  "live_started_at": null,
  "live_ended_at": null,
  "created_at": "2016-07-19T03:41:28Z",
  "updated_at": "2016-07-19T03:41:28Z"
}</pre>
