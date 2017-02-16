

The Statistics Sync REST APIs provide data synchronization of media statistics
(including views, unique views, view time, page views and CCU) from Straas to your site.

## Definitions

| Term | Description |
| --- | --- |
| PV (page views) | Total number of pages where the media (Live of VOD) embedded loaded |
| view count | Total number of the media (Live of VOD) played |
| UU(unique users) | Total number of the media (Live of VOD) played by individual users |
| view time | Total media view time of all users |
| CCU(concurrent user) | The number of users connected at the same time |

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

## Sync Live/VOD view count, view time and unique users

This API provide data synchronization of daily views, unique user views and total view time of
both Live and VOD.

### Endpoint

```
GET <FILL_BY_FE>
```

### Request Headers

| Field | Required | Description |
| --- | --- | --- |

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
| [data.view_count] | integer | number of views |
| [data.unique_view_count] | integer | number of unique-user views |
| [data.view_time] | integer | total view time in seconds |

### Status

```
200
```

### Example

```bash
curl -X GET \
  -H <FILL_BY_FE> \
  "https://<FILL_BY_FE>?media_type=media&update_index=3421&page_size=500"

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
      "view_count": 100,
      "unique_view_count": "60",
      "view_time": 560000
    },
    {
      "index": "4100",
      "time": "2016-03-03T16:00:00.000Z",
      "account" "myaccount",
      "media": "88iikkksdlfwD",
      "mode": "vod",
      "view_count": 200,
      "unique_view_count": "120",
      "view_time": 330000
    },
  ]
}
```

## Sync Live/VOD page view

This API provide data synchronization page views of Live and VOD.

### Endpoint

```
GET <FILL_BY_FE>
```

### Request Headers

| Field | Required | Description |
| --- | --- | --- |

### Request Parameters

| Field | Required | Description |
| --- | --- | --- |
| media_type | O | must be "pageview" |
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
| [data.view_count] | integer | number of page views |

### Status

```
200
```

### Example

```bash
curl -X GET \
  -H <FILL_BY_FE> \
  "https://<FILL_BY_FE>?media_type=pageview&update_index=3421&page_size=500"

Response:
{
  "next_index": "5678",
  "data": [
    {
      "index": "4000",
      "account" "myaccount",
      "media": "dfojiDkfjlasdf9",
      "mode": "live",
      "view_count": 100,
    },
    {
      "index": "4100",
      "account" "myaccount",
      "media": "88iikkksdlfwD",
      "mode": "vod",
      "view_count": 200,
    },
  ]
}
```

## Sync Live concurrent users

This API provide data synchronization concurrent users of Live.

### Endpoint

```
GET <FILL_BY_FE>
```

### Request Headers

| Field | Required | Description |
| --- | --- | --- |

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

### Status

```
200
```

### Example

```bash
curl -X GET \
  -H <FILL_BY_FE> \
  "https://<FILL_BY_FE>?media_type=ccu&update_index=3421&page_size=500"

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
