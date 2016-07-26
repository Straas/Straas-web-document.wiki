# Prerequisites 

Before starting using iframe Embedded Player or SDK Player, you must:
  1. [Register a StraaS account](https://cms-staging.straas.io).
  2. Get StraaS account id and video id.
  3. Take jwt token from your end-user for verifying permission (SDK Player only).

# Stream types

Straas provides two ways to play stream：[iframe Embedded](#iframe) Player and [SDK Player](#player)
. Both ways have three types of stream.

* Video：Only single VOD
* Playlist：A list of VOD playlist
* Live：A live stream


# Utilizing StraaS player

## [iframe Embedded Player](https://github.com/StraaS/web-document/wiki/iframe-Embedded-Player)<a name="iframe"></a>

iframe is a html tag for embedded player, StraaS also support this type. If you don't need any javascript, StraaS iframe embedded player is suitable. StraaS iframe embedded player can't play VOD requiring  payment. If you try to do so, an error will be throwed.

## [SDK Player](https://github.com/StraaS/web-document/wiki/SDK-Player)<a name="player"></a>

SDK Player is completed and more powerful for developer to design advanced player. It supports paywall (payment), html events, such as error, video changed event. You should use SDK Player if high customized player is required or paid content. 