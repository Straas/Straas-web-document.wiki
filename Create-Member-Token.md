### GET /api/v1/account/member_token

Create a new member token for your client. The member token is used for the member level api.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| member_id | Your member&#39;s id | true |  |


### Response Fields

Name : token
Description : Json Web Token

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUxLCJleHAiOjE0Njg5ODYwODd9.n6EiU2chYitOGNLU9hK8ZEfnBH9PL3h_ujkuP3BvMgE
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/member_token?member_id=cp_member</pre>

#### Query Parameters

<pre>member_id: cp_member</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 132
ETag: W/&quot;78fc9d4cb66e3d7870d1d3e563e23e5c&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 99b98bbd-60eb-4a4e-b7f2-e9e43e1ccf8c
X-Runtime: 0.004124</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjEsImV4cCI6MTQ2NzM0OTMyOX0.5tVqlHFU5ZooFlgNWyNTz5ZfVLV8veDjYqBtGb3HnAI"
}</pre>
