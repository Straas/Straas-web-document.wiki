# Introduction
StraaS webhook serves such as porn videos scan, messages diff. It `POST` notification to a specific destination url you subscribe. StraaS webhook provides APIs to subscribe/unsubscribe service by type. Now StraaS webhook only supports type `stream` to scan porn videos.  In the future, StraaS webhoook will support more type of services.

All the APIs use cms app token authorization ([how to get an app token?](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-an-account-service-token)), which you have to provide bear token in request header.

Currently have following functions: 

* 1. Subscribe API
    - `PUT` `https://webhook.straas.net/v1/subscriptions/:type`
* 2. Unsubscribe API
    - `DELETE` `https://webhook.straas.net/v1/subscriptions/:type`
* 3. Get Subscription API
    - `GET` `https://webhook.straas.net/v1/subscriptions/:type`
* 3. Test a Subscritopn API
    - `POST` `https://webhook.straas.net/v1/test/:type`

## Subscribe API

Create/update a subscription. If you use StraaS porn videos scan service, please use type `stream` to subscribe.

### [PUT] `https://webhook.straas.net/v1/subscriptions/:type`

- **Method**: `PUT`
- **Curl**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>" -X PUT \
      -d '{"validation":"<validate notification is from StraaS>", "destination_url": "<url to receive notification>"}' \
      https://webhook.straas.net/v1/subscriptions/:type
```
- **Curl Example**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUsImFjY291bnRfaWQiOiJjbGF4IiwiZXhwIjoxNDk3NTAwOTM2fQ.vo5Hext55K4S5JuyUsj5pakxNvF1VIiNvez-TONoZ0Q" -X PUT \
      -d '{"validation":"straasVal", "destination_url": "https://straas.io"}' \
      https://webhook.straas.net/v1/subscriptions/stream
```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | :type |v|service type to subscribe|`stream` is the only type to support now|

- **Request Body**: `application/json`

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | `validation` | v | validate whether the notification is from StraaS Webhook |   |
    | `destination_url` | v | a url to receive notification from StraaS Webhook |  |

    **E.g.:**

```json
{
  "validation": "straasValidation",
  "destination_url": "https://straas.io"
}
```

- **Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 200 | StatusOK | Request Success |

- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 500 | Internal Server Error | |

## Unsubscribe API

Delete a subscription. If you used StraaS porn videos scan service, please use type `stream` to unsubscribe. 

### [DELETE] `https://webhook.straas.net/v1/subscriptions/:type`

- **Method**: `DELETE`
- **Curl**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>" -X DELETE \
      https://webhook.straas.net/v1/subscriptions/:type
```

- **Curl Example**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUsImFjY291bnRfaWQiOiJjbGF4IiwiZXhwIjoxNDk3NTAwOTM2fQ.vo5Hext55K4S5JuyUsj5pakxNvF1VIiNvez-TONoZ0Q" -X DELETE \
      https://webhook.straas.net/v1/subscriptions/stream
```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | :type |v|service type to subscribe|`stream` is the only type to support now|

- **Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 200 | StatusOK | Request Success |

- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 500 | Internal Server Error | |

## Get Subscription API

Get a type of subscription.

### [GET] `https://webhook.straas.net/v1/subscriptions/:type`

- **Method**: `GET`
- **Curl**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>"
      https://webhook.straas.net/v1/subscriptions/:type
```

- **Curl Example**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUsImFjY291bnRfaWQiOiJjbGF4IiwiZXhwIjoxNDk3NTAwOTM2fQ.vo5Hext55K4S5JuyUsj5pakxNvF1VIiNvez-TONoZ0Q"
      https://webhook.straas.net/v1/subscriptions/stream
```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | :type |v|service type to subscribe|`stream` is the only type to support now|

- **Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 200 | StatusOK | Request Success |

    | Name | Meaning | Note |
    |---|---|---|
    | `account_id` | CMS account_id |  |
    | `type` | webhook service type | ex: `stream` |
    | `validation` | `validation` you provide | validate whether the notification is from StraaS Webhook |
    | `destination_url` | a url to receive notification from StraaS Webhook |  |
    | `created_at` | created time of this subscription |  |

    **E.g.:**

```json
{
  "account_id": "straas",
  "type": "stream",
  "validation": "straasValidation",
  "destination_url": "https://straas.io",
  "created_at": "2017-06-03T14:02:33.728097831+08:00"
}
```


- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 500 | Internal Server Error | |

## Test Subscription API

Test a subscription. After call this API, it `POST` payload of your request body to a destination url you subscribe.

### [POST] `https://webhook.straas.net/v1/test/:type`

- **Method**: `POST`
- **Curl**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer <APP_TOKEN>" -X POST \
      -d '{"payload": <a json object>}' \
      https://webhook.straas.net/v1/test/:type
```

- **Curl Example**: 

```sh
curl -H "Content-Type: application/json" -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUsImFjY291bnRfaWQiOiJjbGF4IiwiZXhwIjoxNDk3NTAwOTM2fQ.vo5Hext55K4S5JuyUsj5pakxNvF1VIiNvez-TONoZ0Q" -X POST \
      -d '{"payload": {"test": 123456} }' \
      https://webhook.straas.net/v1/test/stream
```

- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    |Authorization|v|app token belongs to partner|JWT generated from CMS, contains account_id|

- **Parameters**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | :type |v|service type to subscribe|`stream` is the only type to support now|

- **Request Body**: `application/json`

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | `payload` | v | a json object | this payload would post to your destination url |

    **E.g.:**

```json
{
    "payload": {
        "test": 123456
    }
}
```

- **Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 200 | StatusOK | Request Success |

- **Error Response**:

    | Code | Type | Description |
    | --- | --- | --- |
    | 400 | Bad Request | invalid parameter |
    | 401 | Unauthorized | wrong /expired token |
    | 500 | Internal Server Error | |

### **The Header and Body Post to Destination URL**

This section introduces `header` and `body` which `POST` to your destination url.
 
- **Headers**:

    | Name | Mandatory | Meaning | Note |
    |---|---|---|---|
    | validation |v|validation you subscribe|you can validate whether the notification is from StraaS Webhook|

**E.g.:**

```json
{
  "validation":"straasValidation",
  "host":"https://strass.io",
  "connection":"close",
  "accept-encoding":"gzip",
  "content-type":"application/json",
  "user-agent":"GRequests/0.7",
  "x-forwarded-for":"104.199.210.214, 34.207.163.21",
  "x-forwarded-port":"443",
  "x-forwarded-proto":
  "https","accept":"*/*",
  "x-request-id":"d977c6f3-5b7e-4451-8924-33bcb825eed7",
  "via":"1.1 vegur",
  "connect-time":"0",
  "x-request-start":"1496992423663",
  "total-route-time":"0",
  "content-length":"16"
}
```

- **Body**:

The body is a json object. For example, when you use `[POST] https://webhook.straas.net/v1/test/:type` and request body is

```json
{
  "payload": {
      "test": 123456
  }
}
```

Then your destination url receives a request body as below, including `account_id`, `type`, `payload`

 ```json
{
  "account_id": "straas",
  "type": "stream",
  "payload": {
      "test": 123456
  }
}
```

### **Service type `stream`**

StraaS Webhook provides `stream` type which `POST` notification to your specific destination url when porn videos is scanned . (Before use `stream` type, you should enable this feature from CMS UI)

- **Body**:

The body as below is an example which `POST` to your destination url when porn videos is scanned.

```json
{
  "account_id": "straas",
  "type": "stream",
  "payload": [
     {
      "timestamp": "<RFC3339>",  // timestamp of the event
      "live_id": "asdlflj",
      "event": "live_detection",
      "thumb_url": "https://aaa.bbb.ccc/xxx.jpg",
      "tags": [
        {"name":<TAG>, "rate": <RATE>}
      ]
    },
    ...
  ]
}

```

- **TAG**:

| TAG | meaning | tupu results |
| --- | --- | --- |
| porn | porn | 54bcfc6c329af61034f7c2fc: 0 |
| sexy | sexy | 54bcfc6c329af61034f7c2fc: 1 |
| advertising | advertising | 56a8645b0c800bff40990cf1: 3 |

- **RATE**:

A float number between 0 and 1, if the `RATE` is more higher means scanning result is more accurate