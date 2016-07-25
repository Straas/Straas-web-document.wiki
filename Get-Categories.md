### GET /api/v1/account/categories

Get the video categories.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch | false |  |
| per_page | Number of results to return per page | false |  |


### Response Fields

Name : id
Description : Category id

Name : default
Description : This category is a default category if this field is true. Every account has a default category.

Name : name
Description : Category name

Name : description
Description : Category description

Name : videos_count
Description : The number of videos which is contained in the category

Name : parent_id
Description : The id of the category which contains this category. If this category has no parent_id, then it is not a subcategory.

Name : created_at
Description : Timestamp the category is created at

Name : updated_at
Description : Timestamp the category is updated at

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ2LCJleHAiOjE0Njg5ODYwODd9.C1EHZ3xN7Ka81WnOmbXOz2fZQcqgkwTrq07X8LIpksg
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/categories?page=2&amp;per_page=5</pre>

#### Query Parameters

<pre>page: 2
per_page: 5</pre>

### Response

#### Headers

<pre>Link: &lt;http://example.org/api/v1/account/categories?page=1&amp;per_page=5&gt;; rel=&quot;first&quot;, &lt;http://example.org/api/v1/account/categories?page=1&amp;per_page=5&gt;; rel=&quot;prev&quot;, &lt;http://example.org/api/v1/account/categories?page=5&amp;per_page=5&gt;; rel=&quot;last&quot;, &lt;http://example.org/api/v1/account/categories?page=3&amp;per_page=5&gt;; rel=&quot;next&quot;
Total: 21
Per-Page: 5
Content-Type: application/json
Content-Length: 1147
ETag: W/&quot;f3a3ddb37dc2c0a9e7a26a3afb70ddc8&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 40dcc9a6-cef6-42b4-8a83-2dcc5cd14d80
X-Runtime: 0.008007</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": 157,
    "default": false,
    "name": "category-5",
    "description": "Ipsam quasi dolor quia dolorem dignissimos earum fugiat.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 158,
    "default": false,
    "name": "category-6",
    "description": "Voluptatem qui sapiente exercitationem modi.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 159,
    "default": false,
    "name": "category-7",
    "description": "Rerum labore autem odio quae quasi.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 160,
    "default": false,
    "name": "category-8",
    "description": "Molestiae repudiandae error nihil quia.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 161,
    "default": false,
    "name": "category-9",
    "description": "Neque aut doloribus eveniet dolore labore.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  }
]</pre>
