## Create Token

### POST /api/v1/service/token

Create an account service token.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| uid | Application uid | true |  |
| secret | Application secret | true |  |
| type | Please use account_service to get an account token for account APIs. {account_service, internal_service} | true |  |


### Response Fields

Name : token
Description : JSON Web Token. A token can be alive in 24 hours. After it is expired or invalid, you have to get a new one.

### Request

#### Headers

<pre>Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>POST /api/v1/service/token</pre>

#### Body

<pre>{"uid":"tester","secret":"secret","type":"account_service"}</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 133
ETag: W/&quot;1cba11ac1c5d220d1ad6e8ec6e5523c5&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 6da82376-a2a3-4aef-a046-b94c9da96fba
X-Runtime: 0.604242</pre>

#### Status

<pre>201 Created</pre>

#### Body

<pre>{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQzLCJleHAiOjE0Njg5ODYwODd9.TiUcol4kRTqVJHkICb8JlcE4NXX_9o5EG30UBl7nRyA"
}</pre>
