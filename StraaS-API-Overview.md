This guide provides the general information about StraaS APIs and how to integrate with StraaS service.

* [About StraaS API structure](https://github.com/StraaS/web-document/wiki/StraaS-API-Overview#straas-api-structure)
* [How to integrate with StraaS service](https://github.com/StraaS/StraaS-web-document/wiki/StraaS-API-Overview#integrate-with-straas-service)
 
## StraaS API Structure
StraaS API is composed of the following structure:

`https://app.straas.net/api/<API_VERSION>/<API_TYPE>/<RESOURCE>`

API type indicates different roles and privileges with **app** and **member**. The role of user of **app API** represents account which may be an enterprise or an organization and the role of user of **member API** represents account's members (i.e., the end user in your member system.)

Generally speaking, you should use app APIs to interact with the StraaS service in the server side and use member APIs to access StraaS service in the client side.

For example, you can access a video list with the following app API.

```
curl -X GET --header 'Accept: application/json' \
--header 'Authorization: Bearer <APP_TOKEN>' \
'https://app.straas.net/api/v1/app/videos?page=1'
```

For the client side, you can integrate with the SDK instead of the member APIs. Please refer to the documents of [Web SDK](https://github.com/StraaS/StraaS-web-document/wiki/SDK-Player), [Android SDK](https://github.com/StraaS/StraaS-android-sdk-sample) and [iOS SDK](https://github.com/StraaS/StraaS-iOS-sdk).

More API details are described in [StraaS APIs Documentation](https://straas.github.io/StraaS-web-document/).

## Integrate with StraaS Service
* [Authentication](https://github.com/StraaS/web-document/wiki/Authentication)
* [Register a member avatar in StraaS](https://github.com/StraaS/web-document/wiki/Register-a-member-avatar-in-StraaS)
* [Video uploading](https://github.com/StraaS/web-document/wiki/Video-uploading)
* [Sell your content](https://github.com/StraaS/web-document/wiki/Sell-your-content)
* [How to play a stream](https://github.com/StraaS/web-document/wiki/How-to-play-a-stream)
* [Common Concept](https://github.com/StraaS/web-document/wiki/Common-Concept)
* [Addon for StraaS CMS](https://github.com/StraaS/web-document/wiki/Addon-for-StraaS-CMS)