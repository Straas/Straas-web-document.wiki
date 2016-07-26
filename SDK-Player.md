### Get Started

This section will introduce how to init a SDK player.

* Import Strass SDK

```js
<script src="//app.straas.net/straas_sdk" async></script>
```

<pre><code><span class="hljs-tag">&lt;<span class="hljs-name">script</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"//app.straas.net/straas_sdk"</span> <span class="hljs-attr">async</span>&gt;</span><span class="undefined"></span><span class="hljs-tag">&lt;/<span class="hljs-name">script</span>&gt;</span</code></pre>

Below is a html sample which import Strass SDK and index.js, index.js will introduce how to get player from Straas SDK.

<pre><code class="lang-html"><span class="hljs-meta">&lt;!DOCTYPE html&gt;</span>
<span class="hljs-tag">&lt;<span class="hljs-name">html</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">head</span>&gt;</span> <span class="hljs-tag">&lt;<span class="hljs-name">meta</span> <span class="hljs-attr">charset</span>=<span class="hljs-string">"utf-8"</span>&gt;</span> <span class="hljs-tag">&lt;/<span class="hljs-name">head</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">body</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">div</span> <span class="hljs-attr">id</span>=<span class="hljs-string">"player"</span>&gt;</span>
    <span class="hljs-tag">&lt;/<span class="hljs-name">div</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">script</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"//app.straas.net/straas_sdk"</span> <span class="hljs-attr">async</span>&gt;</span><span class="undefined"></span><span class="hljs-tag">&lt;/<span class="hljs-name">script</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">script</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"./index.js"</span>&gt;</span><span class="undefined"></span><span class="hljs-tag">&lt;/<span class="hljs-name">script</span>&gt;</span>
  <span class="hljs-tag">&lt;/<span class="hljs-name">body</span>&gt;</span>
<span class="hljs-tag">&lt;/<span class="hljs-name">html</span>&gt;</span>
</code></pre>

* Get Straas Player

<pre><code>var Player = StraaS.Player</code></pre>


```js
// index.js
var player

// Since SDK script is downloaded asynchronously, you have to define
// function window.StraaSOnInit in advance. Once script is downloaded,
// window.StraaSOnInit will be called automatically.
window.StraaSOnInit = function StraaSOnInit() {
  console.log('onInit called')

  // window.StraaS is available after SDK is downloaded
  var StraaS = window.StraaS

  // StraaS.Player is the player constructor of StraaS
  var Player = StraaS.Player

  // First argument is a string, which is a css selector, that indicates the parent DOM of the embbed iframe
  // Second argument is an object with all the required and optional configuration.
  // Initializing this constructor will create an <iframe>, which is StraaS player after SDK is downloaded.
  player = new Player('#player', {
    type: Player.Type.PLAYLIST, /* Player.Type.VIDEO (default), Player.Type.VIDEO, Player.Type.PLAYLIST */
    id: '84HhWLCK', // required, put <videoId>'84HhWLCK' for video, or <playlistId>'MNtwmJS4' for playlist
    accountId: 'straas.io', // required, please replace by your own accountId
    token: 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9', // null, if guest
    playerVars: {
      loopPlay: Player.LoopPlay.YES, // Player.LoopPlay.YES, Player.LoopPlay.NO (default)
      autoPlay: Player.AutoPlay.YES, // Player.AutoPlay.YES, Player.AutoPlay.NO (default)
      playlistMenu: Player.PlaylistMenu.YES, // Player.PlaylistMenu.YES (default), Player.PlaylistMenu.NO
    },
    events: {
      onVideoChange: function onVideoChange(event) {
        console.log(event)
        /*
          {
            target: player
            body: {
              video: {
                id: '84HhWLCK'
              }
            }
          }
        */
      },
      onError: function onError(event) {
        console.log(event)
        /*
          {
            target: player
            body: {
              // code: Player.ErrorReasonCode.UNAUTHORIZED // meaning: You haven't logged in
              // code: Player.ErrorReasonCode.FORBIDDEN // meaning: You have logged in, but you don't have permission
              code: Player.ErrorReasonCode.NOT_FOUND // meaning: The resource is not found
              reason: 'Video 84HhWLCK not found'
            }
          }
        */

        // ok, now you can do something like this:
        if (Player.ErrorReasonCode.UNAUTHORIZED === event.body.code) {
          alert(event.body.reason)
        }

        // You can get DOM of iframe through player.getIframe()
        player.getIframe().style.border = '3px solid red'
      },
    },
  })
}
```