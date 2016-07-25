### GET /api/v1/account/ad_banners

Return a list of ad_banners of current account.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch. | false |  |
| per_page | Number of results to return per page. | false |  |


### Response Fields

Name : id
Description : Ad banner id

Name : name
Description : Ad banner name

Name : url
Description : Ad banner image url.

Name : link
Description : Ad banner link

Name : created_at
Description : Ad banner create time

Name : updated_at
Description : Ad banner update time

Name : error
Description : Error

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ0LCJleHAiOjE0Njg5ODYwODd9.VVkE8zdmD71N4D2ttqv03tuC21R9M8H_1vF9nE39l8k
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/ad_banners</pre>

### Response

#### Headers

<pre>Total: 1
Per-Page: 10
Content-Type: application/json
Content-Length: 195
ETag: W/&quot;733f011c7128be7a503b276d7b3938fc&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: a0366d7e-696d-4564-8426-f6f69ad0c54c
X-Runtime: 0.009552</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": 17,
    "account_id": "straas-dev-2",
    "name": "ad-banner-1",
    "image": {
      "url": null
    },
    "link": "http://douglasoconnell.io/lilyan",
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  }
]</pre>
