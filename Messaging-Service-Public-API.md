# Introduction
Besides client side sdks, StraaS messaging service also provides server side api for higher privilege control actions. The server-to-server apis locate in an isolated cluster, which have hostname
#### Hostname: `https://mgp.straas.net`  

All the public apis use app token authorization ([how to get an app token?](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-an-account-service-token)), which you have to provide bear token in request header.

And currently have following functions: 

1. [`POST` `https://mgp.straas.net/public-chatroom`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#post-create-chatroom)
2. [`PUT` `https://mgp.straas.net/manager`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#put-create-or-update-managers-role)
3. [`GET` `https://mgp.straas.net/sync-aggregated-data`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#get-sync-aggregated-data)


### [POST] Create chatroom
Create a chatroom without an owner. Note that the `chat_id` in the response doesn't have to be stored, you can still get the `chat_id` later by providing `chatroom name` to our sdk.
- **Method**: POST `/public-chatroom`
- **Example**: 

    ```sh
      curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>" -X POST \
      -d '{"chatroom_name":"<CHATROOM_NAME>"}' \
      <host>/public-chatroom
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

### [GET] Sync Aggregated Data
Get recently(**within two months**) changed aggregated data of some chats that belong to some account

- **Method**: GET `/sync-aggregated-data`
- **Example**: 

    ```sh
      curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>" \
      <host>/sync-aggregated-data?index=1487060435000&page_size=100
    ```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | `index` | v | use unix time in millisecond as index | couldn't sync data **two months ago**|
    | `page_size` |  | number of results to return | range (1 ~ 1000), default 100 |

- **Request Body**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|


- **Response**:

    **200**

    | Name | Meaning | Note |
    |---|---|---|
    | `next_index` | index for next sync | it would return the same value as input, if there doesn't have any updated aggregated data |
    | `data[]` | array contains aggregated data of chat |  |

    ```json
    {
      "next_index": "1487080435000",
      "data":
      [{
        "chat_id": "58104d56b1e769eb00e266fe",
        "chatroom_name": "chat1",
        "aggregated": [{ "key": "key1", "n": 11 }, { "key": "key2", "n": 22 }]
      }, {
        "chat_id": "58104d56b1e769eb00e777fe",
        "chatroom_name": "chat2",
        "aggregated": [{ "key": "key3", "n": 33 }]
      }]
    }
    ```
- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 500 | Internal Server Error | |