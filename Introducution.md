# Prerequisites 

Before starting using iframe Embedded Player or SDK Player, you must:
  1. [Register a Straas account](https://cms-staging.straas.io).
  2. Get Straas account id and video id.
  3. Take jwt token from your end-user for verifying permission (SDK Player only).

# Stream types

Straas provides two ways to play stream：[iframe Embedded](#iframe) Player and [SDK Player](#player)
. Both ways have three types of stream.

* Video：Only single VOD
* Playlist：A list of VOD playlist
* Live：A live stream


# Two ways for Strass player

## [iframe Embedded Player](https://github.com/StraaS/web-document/wiki/iframe-Embedded-Player)<a name="iframe"></a>

iframe is a html tag for embedded player, Straas also support this type. If no coding is required, Straas iframe embedded player is suitable. Straas iframe embedded player can't play VOD which is required to do payment, if you try to embed a video in iframe which need to pay, it will throw no permission error.

## [SDK Player](https://github.com/StraaS/web-document/wiki/SDK-Player)<a name="player"></a>

SDK Player is completed and more powerful for developer to design advanced player. It supports paywall (payment), html events trigger such as error, video changed event. You should use SDK Player if high customized player is required or video is for sale. 