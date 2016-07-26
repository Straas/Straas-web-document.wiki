### Get Started

This section will introduce how to init a SDK player.

* Import Strass SDK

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



<pre><code class="lang-js"><span class="hljs-comment">// index.js</span>
<span class="hljs-keyword">var</span> player

<span class="hljs-comment">// Since SDK script is downloaded asynchronously, you have to define</span>
<span class="hljs-comment">// function window.StraaSOnInit in advance. Once script is downloaded,</span>
<span class="hljs-comment">// window.StraaSOnInit will be called automatically.</span>
<span class="hljs-built_in">window</span>.StraaSOnInit = <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">StraaSOnInit</span>(<span class="hljs-params"></span>) </span>{
  <span class="hljs-built_in">console</span>.log(<span class="hljs-string">'onInit called'</span>)

  <span class="hljs-comment">// window.StraaS is available after SDK is downloaded</span>
  <span class="hljs-keyword">var</span> StraaS = <span class="hljs-built_in">window</span>.StraaS

  <span class="hljs-comment">// StraaS.Player is the player constructor of StraaS</span>
  <span class="hljs-keyword">var</span> Player = StraaS.Player

  <span class="hljs-comment">// First argument is a string, which is a css selector, that indicates the parent DOM of the embbed iframe</span>
  <span class="hljs-comment">// Second argument is an object with all the required and optional configuration.</span>
  <span class="hljs-comment">// Initializing this constructor will create an &lt;iframe&gt;, which is StraaS player after SDK is downloaded.</span>
  player = <span class="hljs-keyword">new</span> Player(<span class="hljs-string">'#player'</span>, {
    type: Player.Type.PLAYLIST, <span class="hljs-comment">/* Player.Type.VIDEO (default), Player.Type.VIDEO, Player.Type.PLAYLIST */</span>
    id: <span class="hljs-string">'84HhWLCK'</span>, <span class="hljs-comment">// required, put &lt;videoId&gt;'84HhWLCK' for video, or &lt;playlistId&gt;'MNtwmJS4' for playlist</span>
    accountId: <span class="hljs-string">'straas.io'</span>, <span class="hljs-comment">// required, please replace by your own accountId</span>
    token: <span class="hljs-string">'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9'</span>, <span class="hljs-comment">// null, if guest</span>
    playerVars: {
      loopPlay: Player.LoopPlay.YES, <span class="hljs-comment">// Player.LoopPlay.YES, Player.LoopPlay.NO (default)</span>
      autoPlay: Player.AutoPlay.YES, <span class="hljs-comment">// Player.AutoPlay.YES, Player.AutoPlay.NO (default)</span>
      playlistMenu: Player.PlaylistMenu.YES, <span class="hljs-comment">// Player.PlaylistMenu.YES (default), Player.PlaylistMenu.NO</span>
    },
    events: {
      onVideoChange: <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">onVideoChange</span>(<span class="hljs-params">event</span>) </span>{
        <span class="hljs-built_in">console</span>.log(event)
        <span class="hljs-comment">/*
          {
            target: player
            body: {
              video: {
                id: '84HhWLCK'
              }
            }
          }
        */</span>
      },
      onError: <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">onError</span>(<span class="hljs-params">event</span>) </span>{
        <span class="hljs-built_in">console</span>.log(event)
        <span class="hljs-comment">/*
          {
            target: player
            body: {
              // code: Player.ErrorReasonCode.UNAUTHORIZED // meaning: You haven't logged in
              // code: Player.ErrorReasonCode.FORBIDDEN // meaning: You have logged in, but you don't have permission
              code: Player.ErrorReasonCode.NOT_FOUND // meaning: The resource is not found
              reason: 'Video 84HhWLCK not found'
            }
          }
        */</span>

        <span class="hljs-comment">// ok, now you can do something like this:</span>
        <span class="hljs-keyword">if</span> (Player.ErrorReasonCode.UNAUTHORIZED === event.body.code) {
          alert(event.body.reason)
        }

        <span class="hljs-comment">// You can get DOM of iframe through player.getIframe()</span>
        player.getIframe().style.border = <span class="hljs-string">'3px solid red'</span>
      },
    },
  })
}
</code></pre>
