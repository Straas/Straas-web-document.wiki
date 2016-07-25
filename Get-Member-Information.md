### GET /api/v1/account/members/:id

Get the member information.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The member id | true |  |


### Response Fields

Name : id
Description : Your member&#39;s id

Name : email
Description : Your member&#39;s email

Name : membership
Description : Indicates this member has which membership. If the member has subscribed, his has a vip membership.  {vip, free}

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ5LCJleHAiOjE0Njg5ODYwODd9.Y65rY6Dp2GhoDpTn0PKdSjncSgSoNURYC-pL5gLbNPU
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/members/cp_member</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 67
ETag: W/&quot;4a48e62977a40df788e88a34e1c3fa0e&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 00103291-7353-4f0c-8fb6-264de7dc65cb
X-Runtime: 0.004502</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": "cp_member",
  "email": "cp_member@gamil.com",
  "membership": "vip"
}</pre>
