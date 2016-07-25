### GET /api/v1/account/ad_banners/:id

Return an ad_banner of current account.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | Ad Banner id | true |  |


### Response Fields

Name : id
Description : Ad banner id

Name : account_id
Description : Ad banner account Id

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

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ1LCJleHAiOjE0Njg5ODYwODd9.ohDoRKYiea4nzOEIHor2ujsMC7Uu792FWFkKXihb7q4
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/ad_banners/18</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 194
ETag: W/&quot;a0d2ac2f99f5651be0509eb8099cd311&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 176bc505-eb4d-4d3b-86a2-6a19b4c225c5
X-Runtime: 0.006920</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": 18,
  "account_id": "straas-dev-3",
  "name": "ad-banner-2",
  "image": {
    "url": null
  },
  "link": "http://murazik.info/eve.bashirian",
  "created_at": "2016-07-19T03:41:27Z",
  "updated_at": "2016-07-19T03:41:27Z"
}</pre>
