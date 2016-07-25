### GET /api/v1/account/videos

Get the video list.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch | false |  |
| per_page | Number of results to return per page | false |  |
| ids | Video ids | false |  |
| category_ids | Category ids | false |  |
| tag_ids | Tag ids | false |  |
| order_by | Specifies the method used to order entries in the API response. {create_time} | false |  |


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

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjU4LCJleHAiOjE0Njg5ODYwODh9.GSbZFDKdVDwBjdxDhAN45UiXIE6Kntt1AJwY8TBF25g
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/videos?page=1&amp;per_page=5</pre>

#### Query Parameters

<pre>page: 1
per_page: 5</pre>

### Response

#### Headers

<pre>Total: 1
Per-Page: 5
Content-Type: application/json
Content-Length: 1260
ETag: W/&quot;bec7f4b3939bc49dea64edeea675ffde&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 9c646c6e-8cea-4641-815b-c242a4b07d89
X-Runtime: 0.030569</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": "dwSAXXwP",
    "account_id": "straas-dev-18",
    "title": "Eveniet vel voluptate voluptates.",
    "synopsis": "Non ullam quam placeat et eos velit sed.",
    "public": true,
    "accomplished": true,
    "duration": 4611692,
    "resolution": "_1080p",
    "privacy": "PUBLIC",
    "available": true,
    "available_from": null,
    "available_till": null,
    "stream_url": "http://example.com/test.m3u8",
    "metadata": {
      "id": 9,
      "author": null,
      "location": null,
      "language": null,
      "video_id": "dwSAXXwP",
      "updated_at": "2016-07-19T03:41:28Z"
    },
    "poster_url": null,
    "thumbnail_urls": null,
    "download_urls": {
      "source": "gs://straasio-vod-raw-staging-as/straas-dev-18/201607190341_dwSAXXwP"
    },
    "embed_url": "https://app-staging.straas.net/straas-dev-18/videos/dwSAXXwP",
    "thumbnail_set": null,
    "category": {
      "id": 184,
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
      "id": 23,
      "name": "ad-tag-3",
      "url": "http://romaguera.org/nolan.greenfelder",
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
  }
]</pre>
