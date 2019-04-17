The Statistics Sync REST APIs provide data synchronization of media statistics from StraaS to your site.

<!-- TOC -->

- [Definitions](#definitions)
- [Concept](#concept)
- [Authentication](#authentication)
- [Sync Live/VOD view count, view time and unique users](#sync-livevod-view-count-view-time-and-unique-users)
  - [Endpoint](#endpoint)
  - [Request Headers](#request-headers)
  - [Request Parameters](#request-parameters)
  - [Response](#response)
  - [Status](#status)
  - [Example](#example)
- [Sync Live/VOD Hit Count](#sync-livevod-hit-count)
  - [Endpoint](#endpoint-1)
  - [Request Headers](#request-headers-1)
  - [Request Parameters](#request-parameters-1)
  - [Response](#response-1)
  - [Status](#status-1)
  - [Example](#example-1)
- [Sync Live concurrent users](#sync-live-concurrent-users)
  - [Endpoint](#endpoint-2)
  - [Request Headers](#request-headers-2)
  - [Request Parameters](#request-parameters-2)
  - [Response](#response-2)
  - [Status](#status-2)
  - [Example](#example-2)

<!-- /TOC -->

## Definitions

| Term | Description |
| --- | --- |
| hit_count | Number of times the media (Live or VOD) hit |
| hit_uu | Number of distinct users who ever loaded the media (Live or VOD) hit |
| play_count | Number of times the media (Live or VOD) played |
| play_uu | Number of distinct users who ever played the media (Live or VOD) |
| play_duration | Total play time of the media (Live or VOD) in seconds |

## Concept

Straas writes change records with monotonic increasing index when new statistics are generated.
In each synchronization round, you calls sync API to retrieve changes larger than your last seen index
with ascending order repeatedly until no more changes.

For example, assume your last seen index is 5 (i.e. statistics with index 0 ~ 4 already persisted in your database),
you could sync data in following steps:

1. Call sync API with index 5, Straas returns changes with index 16, 27 and 38
1. Call sync API again with 38 (last seen), Straas returns changes with index 49, 70
1. Call sync API again with 70 (last seen), Straas returns no more changes
1. Sleep for a while (30 ~ 60 seconds are recommended) then repeat step 1

Note that each ```media_type``` uses different index, please store last seen index of different media_type **separately**.
Note that returned index are in ascending order but **NOT** continuous number.

## Authentication

These APIs are authenticated through an **application token**. Knowing how to create and get an **application token** please refer [application token document](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-an-account-service-token).

## Sync Live/VOD view count, view time and unique users

This API provides data synchronization of **daily** statistics of both Live and VOD.

### Endpoint

```
GET https://app.straas.net/api/v1/app/sync/statistic
```

### Request Headers

| Field | Required | Description |
| --- | --- | --- |
| Authorization | O | Bearer <application_token> |
- refer to [Authentication](#authentication) sessoin, for more details about `application token`

### Request Parameters

| Field | Required | Description |
| --- | --- | --- |
| media_type | O | must be "media" |
| update_index | O | the last seen index |
| page_size | X | Number of results to return per page (100 ~ 3000), default is 1000 |

### Response

| Field | Type | Description |
| --- | --- | --- |
| next_index | string | update_index for next sync API requests |
| data | array | media statistics data |
| [data.index] | string | id of the record  |
| [data.time] | string | timestamp at the beginning of the day in RFC3339 |
| [data.account] | string | user account |
| [data.media] | string | live ID or VOD ID |
| [data.mode] | string | media mode, "vod" or "live" |
| [data.hit_count] | integer | Number of times the media (Live or VOD) embedded page loaded  |
| [data.hit_uu] | integer | Number of distinct users who ever loaded the media (Live or VOD) embedded page |
| [data.play_count] | integer | Number of times the media (Live or VOD) played |
| [data.play_uu] | integer | Number of distinct users who ever played the media (Live or VOD) |
| [data.play_duration] | integer | Total play time of the media (LIve or VOD) in seconds |

### Remark

| Item | Description |
| --- | --- |
| Data point interval | 1 Day |
| Update interval | 15 minutes |

### Status

```
200
```

### Example

```bash
curl -X GET \
  -H "Authorization: Bearer <YOUR_TOKEN>" \
  "https://app.straas.net/api/v1/app/sync/statistic?media_type=media&update_index=3421&page_size=500"

Response:
{
  "next_index": "5678",
  "data": [
    {
      "index": "4000",
      "time": "2016-03-03T16:00:00.000Z",
      "account" "myaccount",
      "media": "dfojiDkfjlasdf9",
      "mode": "live",
      "hit_count": 210,
      "hit_uu": 110,
      "play_count": 130,
      "play_uu": 100,
      "play_duration": 560000
    },
    {
      "index": "4100",
      "time": "2016-03-03T16:00:00.000Z",
      "account" "myaccount",
      "media": "88iikkksdlfwD",
      "mode": "vod",
      "hit_count": 200,
      "hit_uu": 100,
      "play_count": "120",
      "play_uu": 90,
      "play_duration": 330000
    },
  ]
}
```

## Sync Live/VOD Hit Count

This API provides data synchronization hit count of Live and VOD.
Please note that hit count is accumulated data, **NOT** daily statistics.

### Endpoint

```
GET https://app.straas.net/api/v1/app/sync/statistic
```

### Request Headers

| Field | Required | Description |
| --- | --- | --- |
| Authorization | O | Bearer <application_token> |
- refer to [Authentication](#authentication) sessoin, for more details about `application token`

### Request Parameters

| Field | Required | Description |
| --- | --- | --- |
| media_type | O | must be "hit_count" |
| update_index | O | the last seen index |
| page_size | X | Number of results to return per page (100 ~ 3000), default is 1000 |

### Response

| Field | Type | Description |
| --- | --- | --- |
| next_index | string | update_index for next sync API requests |
| data | array | media statistics data |
| [data.index] | string | id of the record  |
| [data.account] | string | user account |
| [data.media] | string | live ID or VOD ID |
| [data.mode] | string | media mode, "vod" or "live" |
| [data.value] | integer | number of page views |

### Remark

| Item | Description |
| --- | --- |
| Data point interval | N/A, hit count is accumulated data |
| Update interval | 1 minutes |

### Status

```
200
```

### Example

```bash
curl -X GET \
  -H "Authorization: Bearer <YOUR_TOKEN>" \
  "https://app.straas.net/api/v1/app/sync/statistic?media_type=hit_count&update_index=3421&page_size=500"

Response:
{
  "next_index": "5678",
  "data": [
    {
      "index": "4000",
      "account" "myaccount",
      "media": "dfojiDkfjlasdf9",
      "mode": "live",
      "value": 100,
    },
    {
      "index": "4100",
      "account" "myaccount",
      "media": "88iikkksdlfwD",
      "mode": "vod",
      "value": 200,
    },
  ]
}
```

## Sync Live concurrent users

This API provides data synchronization concurrent users of Live.

### Endpoint

```
GET https://app.straas.net/api/v1/app/sync/statistic
```

### Request Headers

| Field | Required | Description |
| --- | --- | --- |
| Authorization | O | Bearer <application_token> |
- refer to [Authentication](#authentication) sessoin, for more details about `application token`

### Request Parameters

| Field | Required | Description |
| --- | --- | --- |
| media_type | O | must be "ccu" |
| update_index | O | the last seen index |
| page_size | X | Number of results to return per page (100 ~ 3000), default is 1000 |

### Response

| Field | Type | Description |
| --- | --- | --- |
| next_index | string | update_index for next sync API requests |
| data | array | media statistics data |
| [data.index] | string | id of the record  |
| [data.time] | string | timestamp in RFC3339 |
| [data.account] | string | user account |
| [data.media] | string | live ID or VOD ID |
| [data.value] | integer | number of page views |

### Remark

| Item | Description |
| --- | --- |
| Data point interval | 1 minutes |
| Update interval | 1 minutes |

### Status

```
200
```

### Example

```bash
curl -X GET \
  -H "Authorization: Bearer <YOUR_TOKEN>" \
  "https://app.straas.net/api/v1/app/sync/statistic?media_type=ccu&update_index=3421&page_size=500"

Response:
{
  "next_index": "5678",
  "data": [
    {
      "index": "4000",
      "time": "2016-03-03T16:01:00.000Z",
      "account" "myaccount",
      "media": "dfojiDkfjlasdf9",
      "value": 100
    },
    {
      "index": "4100",
      "time": "2016-03-03T16:08:00.000Z",
      "account" "myaccount",
      "media": "88iikkksdlfwD",
      "value": 200
    },
  ]
}
```
