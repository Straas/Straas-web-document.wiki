# NOTE: API in this document will be online on 29, Oct.
# Introduction
Besides client side sdks, StraaS messaging service also provides server side api for higher privilege control actions. The server-to-server apis locate in an isolated cluster, which have hostname
#### Hostname: `https://mgp.straas.net`  

All the public apis use app token authorization ([how to get an app token?](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-an-account-service-token)), which you have to provide bear token in request header.

And currently have following functions: 

1. [`POST` `https://mgp.straas.net/public_chatroom`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#post-create-chatroom)
2. [`PUT` `https://mgp.straas.net/manager`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#put-create-or-update-managers-role)


### [POST] Create chatroom
Create a chatroom without an owner. Note that the `chat_id` in the response doesn't have to be stored, you can still get the `chat_id` later by providing `chatroom name` to our sdk.
- **Method**: POST `/public_chatroom`
- **Example**: 

    ```sh
      curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>" -X POST \
      -d '{"chatroom_name":"<CHATROOM_NAME>"}' \
      <host>/public_chatroom
    ```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|

- **Request Body**: `application/x-www-form-urlencoded` or `application/json`

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | `chatroom_name` | v |  |  |

    **E.g.:**

    ```json
    {
      "chatroom_name": "straas-test"
    }
    ```

- **Response**:

    **200**

    | Name | Meaning | Note |
    |---|---|---|
    | `chat_id` | unique id of chat | mongo generated id |

    ```json
    {
      "chat_id": "58104d56b1e769eb00e266fe"
    } 
    ```
- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 409 | Conflict | chat existed |
    | 500 | Internal Server Error | |

### [PUT] Create or update manager's role
Change a member's role to be `LOCAL_MANAGER` or `NORMAL`. (Detail about the role is in [here](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service#roles-of-messaging-service))
- **Method**: PUT `/manager`
- **Example**: 

    ```sh
      curl -H "Content-Type: application/json" -H "Authorization: Bearer <TOKEN>" -X PUT \
      -d '{"member_id":"<MEMBER_ID>","chatroom_name":"<CHATROOM_NAME>","role":"<ROLE>"}' \
      <host>/manager
    ```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|

- **Request Body**: `application/x-www-form-urlencoded` or `application/json`

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | `member_id` | v |  |  |
    | `chatroom_name` | v |  |  |
    | `role` | v |  | enum: `LOCAL_MANAGER`, `NORMAL` |

    **E.g.:**

    ```json
    {
      "member_id": "test@straas.io",
      "chatroom_name": "straas-test",
      "role": "LOCAL_MANAGER"
    }
    ```

- **Response**:

    **200**

    | Name | Meaning | Note |
    |---|---|---|
    | `ok` |  |  |

    ```json
    {} 
    ```
- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 404 | Not Found | chat/member not found |
    | 500 | Internal Server Error | | 