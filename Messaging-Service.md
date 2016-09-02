# Messaging Service
(Constructing)
To start using StraaS Messaging Service, you need to assure you have registered an account in [cms.straas.io](https://cms.straas.io), and register your member data to **StraaS** by this [tutorial.](https://github.com/StraaS/StraaS-web-document/wiki/Register-a-member-avatar-in-StraaS#create-a-new-member)
## Two kinds of Messaging SDKs
There are 2 kinds of Messaging SDK, first is iframe sdk and second is javascript sdk. Iframe SDK provides an UI template for you to quickly integrate StraaS Messaging Service into your webpage, and the javascript sdk provides you the largest flexibility to utilize our messageing service to make your own customize UI

## Messaging Iframe SDK
StraaS iframe sdk provides an UI-included sdk, to help you seamlessly integrate StraaS's chatroom into your web application.
### Getting Started
The sample HTML page below creates an iframe embedded chatroom into your webpage.
```html
<!DOCTYPE html>
<html>
  <body>
    <!-- 1. The <iframe> (and chatroom) will replace this <div> tag. -->
    <div id="chatroom"></div>

    <script>
      // 2. This code loads the iframe chatroom API code asynchronously.
      var tag = document.createElement('script');

      tag.src = "mgr.straas.net/iframe/sdk";
      var firstScriptTag = document.getElementsByTagName('script')[0];
      firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);

      // 3. This function creates an <iframe> (and StraaS Chatroom)
      //    after the API code downloads.
      var StraaSChatroom;
      function onStraaSChatroomIframeReady() {
        chatroom = new StraaS.Chatoom('chatroom', {
          appId: <app id provided from StraaS>,
          roomId: <room id of the pre-created room>,
          memberId: <member jwt by StraaS CMS of your memeber>,
          height: '390',
          width: '640',
          events: {
            'onReady': onChatroomReady,
            'onError': onChatroomError,
            'onGuestLogin': onGuestLogin // This api will be called when a guest user try to type in a member only chatroom
          }
        })
      }

      // 4. The API will call this function when the chatroom is ready.
      function onChatroomReady() {
         console.log('chatroom is ready')
      }

      function onChatroomError(e) {
         console.log('sth wrong')
      }
      
      function onGuestLogin(e) {
         console.log('a guest want to login, usually prompts a login UI')
      }
    </script>
  </body>
</html>
```

### Initiate a iframe messaging sdk 
To initiate a messaging iframe sdk you need to provides both `roomid` and the `member token`([reference](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-a-member-token)))

### Enter a room

## Messaging Javascript SDK