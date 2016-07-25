### GET /api/v1/member/videos/:id

The end user can only get the video details which are authorized. Otherwise, the response will be a `unauthorized resource` error.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The video id | true |  |


### Response Fields

Name : id
Description : video id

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

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjYzLCJleHAiOjE0Njg5ODYwODl9.J_xZkVIRw0HhxikZgmqlQb12o7oz9RT8bgCo9h0opZQ
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/member/videos/Nmx2eZx4</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 1238
ETag: W/&quot;ab9e7938e6e0ad3a9a4d431d5f55f37e&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 92f8a871-a63f-4c68-bf15-0f182423e0a7
X-Runtime: 0.024502</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": "Nmx2eZx4",
  "title": "Non qui sint optio odit.",
  "synopsis": "Fugit commodi quaerat enim et consequatur quia consequatur voluptates.",
  "public": true,
  "accomplished": true,
  "duration": 7796243,
  "resolution": "_1080p",
  "privacy": "PUBLIC",
  "available": true,
  "available_from": null,
  "available_till": null,
  "stream_url": "http://example.com/test.m3u8",
  "metadata": {
    "id": 12,
    "author": null,
    "location": null,
    "language": null,
    "video_id": "Nmx2eZx4",
    "updated_at": "2016-07-19T03:41:29Z"
  },
  "poster_url": null,
  "thumbnail_urls": null,
  "download_urls": {
    "source": "gs://straasio-vod-raw-staging-as/straas-dev-36/201607190341_Nmx2eZx4"
  },
  "embed_url": "https://app-staging.straas.net/straas-dev-36/videos/Nmx2eZx4",
  "thumbnail_set": null,
  "category": {
    "id": 200,
    "default": true,
    "name": "未分類",
    "description": "預設分類",
    "videos_count": 0,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:29Z",
    "updated_at": "2016-07-19T03:41:29Z"
  },
  "ad_tag": {
    "id": 32,
    "name": "ad-tag-13",
    "url": "http://wisoky.io/wilbert",
    "default": false,
    "created_at": "2016-07-19T03:41:29Z",
    "updated_at": "2016-07-19T03:41:29Z"
  },
  "user": null,
  "tags": [

  ],
  "statistic_summary": null,
  "live_id": null,
  "live_started_at": null,
  "live_ended_at": null,
  "created_at": "2016-07-19T03:41:29Z",
  "updated_at": "2016-07-19T03:41:29Z"
}</pre>
