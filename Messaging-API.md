# NOTE: API in this document will be online on 29, Oct.
# Introduction
Besides client side sdks, StraaS messaging service also provides server side api for higher privilege control actions. The server-to-server apis locate in an isolated cluster, which have hostname
#### Hostname: `https://mgp.straas.net`  

And currently have following functions: 

### [POST] Create chatroom
create a chatroom without and owner, app token authorization ([how to get an app token?](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-an-account-service-token)) is needed.
- **Client**:
    1. partner's server who uses StraaS Messaging Service

- **Method**: POST `/public_chatroom`
- **Example**: 

    ```sh
      curl -H "Content-Type: application/json" -H "Authorization: Bearer <TOKEN>" -X POST \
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

    **Ex:**

    ```json
    {
      "chatroom_name": "khtest"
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
Change some member's role to be `LOCAL_MANAGER or `NORMAL` . (Detail about the role is in [here](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service#roles-of-messaging-service))
authorization is needed

- **Client**:
    1. partner's server who uses StraaS Messaging Service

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

- **Request Body**: `application/x-www-form-urlencoded` 或是 `application/json`

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | `member_id` | v |  |  |
    | `chatroom_name` | v |  |  |
    | `role` | v |  | enum: `LOCAL_MANAGER`, `NORMAL` |

    **E.g.:**

    ```json
    {
      "member_id": "kueihuachen@ikala.tv",
      "chatroom_name": "khtest",
      "role": "LOCAL_MANAGER"
    }
    ```

- **Response**:

    **200**

    | Name | Meaning | Note |
    |---|---|---|
    | `ok` |  |  |

    ```json
    {
      "ok": "true"
    } 
    ```
- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 404 | Not Found | chat/member not found |
    | 500 | Internal Server Error | | 