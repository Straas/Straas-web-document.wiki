### POST /api/v1/account/members

Create a new member. This API is used to create a cms user when your member sign up completely.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | Your member&#39;s id | true |  |
| email | Your member&#39;s email | true |  |


### Response Fields

Name : id
Description : Your member&#39;s id

Name : email
Description : Your member&#39; email

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUwLCJleHAiOjE0Njg5ODYwODd9.7BrfQuAiy5jLpAYxGalXMqomBCy22yrsT8xkKZNCV44
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>POST /api/v1/account/members</pre>

#### Body

<pre>{"id":"cp_member","email":"cp_member@gamil.com"}</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 48
ETag: W/&quot;c3d946b869a989576f7bfd17eba545e7&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: cb427f45-ec34-4011-8a0f-7acb88895dcc
X-Runtime: 0.006251</pre>

#### Status

<pre>201 Created</pre>

#### Body

<pre>{
  "id": "cp_member",
  "email": "cp_member@gmail.com"
}</pre>
