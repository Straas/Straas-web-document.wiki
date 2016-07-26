Straas provides two ways to play stream.

# Prerequisites 

Before starting using iframe Embed Player or SDK Player, you must:
  1. Register a straas account.
  2. Get straas account id and video id.
  3. Take jwt token from your end-user for verify permission (SDK Player only).

### [iframe Embed Player](https://github.com/StraaS/web-document/wiki/iframe-Embed-Player)

iframe is a html tag for embed player. Straas also provides this type, if no coding is required, Straas iframe player is suitable. Straas iframe player can't play VOD which is required to do payment, if you try to embed a  VOD in iframe which need to pay it will throw unauthorized error.

### [SDK Player](https://github.com/StraaS/web-document/wiki/SDK-Player)

SDK Player is complete and more powerful for developer to design advanced player. It supports paywall, html events trigger. You should use SDK Player if high customized player is required or VOD need to pay. 