# WebRTC in Browser

## Overview

StraaS provides a set of APIs for browsers to broadcast, utilizing WebRTC WebAPIs.
Typical WebRTC signalling is now a dedicated API call to start broadcasting.

## Prerequisite

- Acquire stream key of the live event, via StraaS CMS portal.

## Getting Started

1. Prepare your MediaStream using WebAPI `MediaDevices.getUserMedia()`

```
mediaDevices.getUserMedia({
  audio: true,
  video: {
    width: { min: 1280 },
    height: { min: 720 },
  }
})
```

## APIs

- API Host: `rtc-middleware-production.straas.io`

### Start Broadcasting

- Path: `POST /broadcasts/webrtc`
- Headers: `Content-Type: application/json`
- Request Parameters:

  | Name | Required | Description | Type |
  |---|---|---|---|
  | stream_key | V | Stream key of the live event. | string |
  | sdp | V | Offer SDP. Candidate information must be appended. | string |

- Response Status: `200`
- Response Fields:

  | Name | Description | Type |
  |---|---|---|
  | sdp | Answer SDP. | string |
  | remoteCandidates | List of remote candidates strings. | list |

### Stop Broadcasting

- Path: `DELETE /broadcasts/webrtc`
- Headers: `Content-Type: application/json`
- Request Parameters:

  | Name | Required | Description | Type |
  |---|---|---|---|
  | stream_key | V | Stream key of the live event. | string |

- Response Status: `200`