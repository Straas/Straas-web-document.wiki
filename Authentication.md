To make authenticated calls to StraaS APIs, you should get an access token first.
Once you obtain the token, you can start using it to make authenticated requests.
StraaS APIs use token-based authentication. The BEARER token should
be provided in an Authorization header for all API calls.

## Access tokens
There are two kinds of APIs, account level APIs and member level APIs,
indicating different privileges. You need different types of access tokens
to access these two types of APIs.

**Account service tokens** grant access to account level APIs, which are used
to access the assets including videos, playlists, monetization settings and 
the member’s data under a specific StraaS account. Most actions can be achieved
by account level APIs.

**Member tokens** represent access to Member level APIs, which are in charge
of access control of end users (i.e. audiences). Members can only access their
own assets such as a paid video or a public playlist by member tokens.

## Get an account service token
1. To get an account service token, you should get the **uid** and **secret** from StraaS team at first.

2. Send a **POST** request to [create account token API](https://straas.github.io/web-document/#accountservice-create-token) to get a valid access token:
```
curl -X POST --header "Content-Type: application/x-www-form-urlencoded" \
-d "uid=<YOUR_APPLICATION_UID>&secret=<YOUR_APPLICATION_SECRET>&type=account_service" \
"https://cms.straas.io/api/v1/service/token"
```

3. On successful authentication the response will look like this:
```
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjg4MywiZXhwIjoxNDY4NTcyNDMyfQ.mfSXrlBtGLckF3X3Ig5sCH-wX2-9grOpXw0BOsM_PWs"
}
```

## Get a member token
1. To get a member token, you need to get an **account service token** and create a StraaS member first.

2. Send a **GET** request to [create member token API](https://straas.github.io/web-document/#membertoken-create-member-token) to get a member token for your client:

```
curl -X GET -H "Content-Type: application/x-www-form-urlencoded" \
-H "Authorization: Bearer <YOUR_ACCOUNT_TOKEN>" \
"https://cms.straas.io/api/v1/account/member_token?member_id=<MEMBER_ID>"
```

3. On successful authentication the request returns a token in the following form:
```
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjEsImV4cCI6MTQ2NzM0OTMyOX0.5tVqlHFU5ZooFlgNWyNTz5ZfVLV8veDjYqBtGb3HnAI"
}
```

## Making Authenticated API Requests
Once you get the token, you can add the following header to your request
`Authorization: Bearer <YOUR_TOKEN>` to make an authenticated requests.
The `<YOUR_TOKEN>` is the value of the account service token(for account level API)
or the member token(for member level API).

Here’s an example:
```
curl -X GET -H "Content-Type: application/x-www-form-urlencoded" \
-H "Authorization: Bearer <YOUR_TOKEN>" \
"https://cms.straas.io/api/v1/account/videos"
```