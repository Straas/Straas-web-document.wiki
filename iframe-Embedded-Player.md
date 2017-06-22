# Get Started

This section introduces how to use StraaS iframe Embedded Player, it's easy to play three types of StraaS stream：[Video](#video), [Playlist](#playlist) and [Live](#live)

## Video

### Url format

```
https://app.straas.net/[account_id]/videos/[video_id]
```

### Embedded html example

```html
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="640" height="360" src="https://app.straas.net/straas-dev/videos/zKhrsFP6?autoplay=1&loop=1"></iframe>
```

In this example, account_id is "straas-dev", video_id is "zKhrsFP6".

Attribute src includes two query parameters：`autoplay` and `loop`. `autoplay` plays the video at the time player is loaded. `loop` play the same vod or next vod in the playlist.

### Params

|Name|Value|Meaning|Mandatory|Note|
|--- |--- |--- |--- |--- |
|autoplay|[1, 0]|If set to 1, video will autoplay|no|default 0 (false)|
|loop|[1, 0]|If set to 1, video will loop|no|default 0 (false)|
|muted|[1, 0]|If set to 1, video will mute|no|default 0 (false)|
|views_count|[1, 0]|If set to 1, player will show views count|no|default 1 (true)|
|object_fit|[contain, cover]|Set object fit mode for video and poster|no|default contain|

## Playlist

### Url format

```
https://app.straas.net/[account_id]/playlists/[playlist_id]
```

### Embedded html example

```html
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="940" height="360" src="https://app.straas.net/straas-dev/playlists/v5WchcLs?autoplay=1&loop=1&menu=1"></iframe>
```

In this example, attribute src has a new parameter in query: `menu`, which means showing playlist menu when the value is 1.

### Params

|Name|Value|Meaning|Mandatory|Note|
|--- |--- |--- |--- |--- |
|autoplay|[1, 0]|If set to 1, playlist will autoplay|no|default 0 (false)|
|loop|[1, 0]|If set to 1, playlist will loop|no|default 0 (false)|
|muted|[1, 0]|If set to 1, video will mute|no|default 0 (false)|
|menu|[1, 0]|If set to 1, it will show playlist menu|no|default 1 (true)|
|object_fit|[contain, cover]|Set object fit mode for video and poster|no|default contain|

## Live

### Url format

```
https://app.straas.net/[account_id]/lives/[live_id]
```

### Embedded html example

```html
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="940" height="360" src="https://app.straas.net/straas-dev/lives/v5WabcLs?autoplay=1"></iframe>
```

### Params

|Name|Value|Meaning|Mandatory|Note|
|--- |--- |--- |--- |--- |
|autoplay|[1, 0]|If set to 1, live will autoplay|no|default 0 (false)|
|muted|[1, 0]|If set to 1, video will mute|no|default 0 (false)|
|views_count|[1, 0]|If set to 1, player will show content views count|no|default 1 (true)|
|users_count|[1, 0]|If set to 1, player will show current online users count|no|default 1 (true)|
|object_fit|[contain, cover]|Set object fit mode for video and poster|no|default contain|
