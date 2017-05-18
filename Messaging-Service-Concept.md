# Core Value
StraaS messaging service are dedicated to build a messaging sdk for live broadcasting, OTT, education and all kinds of applications needing a stable and scalable messaging platform to support hundreds of thousands concurrent user interacting in a single chat.

To fit in OTT scenarios, StraaS also provides management UI from our iframe sdk. Our management functions including `delete inappropriate message`, `blocked specific users`, `add manager` ...etc to help our customers could have better messaging experience.

In following sections, we will explain some design rationale through to help our clients have better understandings of our technology.

## 2 types of messages
In StraaS messaging service, we define to types of messaging to fit to different applications. Theses 2 types are 
1. text messages
2. data messages

The main differences of these 2 types are: 
  1. `text messages`: This kind of messages are limited by the input interval, user privilege.
  2. `data messages`: This kind of messages are used to broadcast data and are not subjected to the input interval and user privilege.

And for data messages, there are 2 more different types of data to send, raw data and aggregated data:
  1. `raw data`: Raw data are used to broadcast json to users, e.g.: the current live shopping item for eCommerce. This kind of data could transports larger data size (2048 characters), and the available rps is smaller than others.
  2. `aggregated data`: Aggregated data is designed for data which is highly correlated and could be compressed into a smaller size. This kind of data could have higher rps, but the receiver could received constant frequency, by which the UI performance could be significantly improved.