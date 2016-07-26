## API Levels
There are two kinds of APIs, account level APIs and member level APIs,
indicating different privileges.

Account level APIs are used to access the assets including videos, playlists,
monetization settings and the member’s data under a StraaS account. Most actions
can be achieved by these APIs.

Member level APIs are in charge of access control of end users (i.e. audiences).
Members can only access their own assets such as a paid video or a public
playlist by member tokens.

## Authenticate your API calls
To make authenticated calls to StraaS APIs, you should get an access token at
first. Once you obtain the token, you can start using it to make authenticate
requests. We use token based authentication. The BEARER token should be provided
in an Authorization header for all account APIs and all member APIs.

### Get an account level token
To get an account level API token, you should get the **uid** and **secret**
from StraaS team at first.

Send a **POST** request to [create account token API](https://straas.github.io/web-document/#accountservice-create-token) to get a valid access token:
```
curl -X POST --header "Content-Type: application/x-www-form-urlencoded" \
-d "uid=<YOUR_APPLICATION_UID>&secret=<YOUR_APPLICATION_SECRET>&type=account_service" \
"https://cms.straas.io/api/v1/service/token"
```

On successful authentication the request returns a token in the following form:
```
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjg4MywiZXhwIjoxNDY4NTcyNDMyfQ.mfSXrlBtGLckF3X3Ig5sCH-wX2-9grOpXw0BOsM_PWs"
}
```

Once you get the account level token, you can use it in your next account level API requests.

### Get a member level token
To get a member level API token, you need to get an **account level token** and 
**member id** first.

Send a **GET** request to [create member token API](https://straas.github.io/web-document/#membertoken-create-member-token) to get a member token for your client:

```
curl -X GET --header "Content-Type: application/x-www-form-urlencoded" \
--header "Authorization: Bearer <YOUR_ACCOUNT_TOKEN>" \
"https://cms.straas.io/api/v1/account/member_token?member_id=<MEMBER_ID>"
```

On successful authentication the request returns a token in the following form:
```
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjEsImV4cCI6MTQ2NzM0OTMyOX0.5tVqlHFU5ZooFlgNWyNTz5ZfVLV8veDjYqBtGb3HnAI"
}
```

Once you get the member level token, you can use it in your next member level API requests.
