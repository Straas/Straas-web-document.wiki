iframe is a html tag which is simple to embed on html page.

Straas iframe Embed Player have 3 types of player.
* Video：Only single VOD
* Playlist：A list of VOD playlist
* Live：A live stream

### Video

* url format

<pre><code class="lang-link">https://app.straas.net/[account_id]/videos/[video_id]
</code></pre>

* Embed html example

```js
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="640" height="360" src="https://app.straas.net/straas-dev/videos/zKhrsFP6?autoplay=1&loop=1"></iframe>
```

<pre><code class="lang-html"><span class="hljs-tag">&lt;<span class="hljs-name">iframe</span> <span class="hljs-attr">frameborder</span>=<span class="hljs-string">"0"</span> <span class="hljs-attr">allowfullscreen</span>=<span class="hljs-string">"allowfullscreen"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"640"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"360"</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"https://app.straas.net/straas-dev/videos/zKhrsFP6?autoplay=1&amp;loop=1"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">iframe</span>&gt;</span>
</code></pre>

* Params

<table>
<thead>
<tr>
<th>Name</th>
<th>Value</th>
<th>Meaning</th>
<th>Mandatory</th>
<th>Note</th>
</tr>
</thead>
<tbody>
<tr>
<td>autoplay</td>
<td>[1, 0]</td>
<td>If set to 1, playlist will autoplay</td>
<td>no</td>
<td>default 0 (false)</td>
</tr>
<tr>
<td>loop</td>
<td>[1, 0]</td>
<td>If set to 1, playlist will loop</td>
<td>no</td>
<td>default 0 (false)</td>
</tr>
<tr>
<td>menu</td>
<td>[1, 0]</td>
<td>If set to 1, it will show playlist menu</td>
<td>no</td>
<td>default 1 (true)</td>
</tr>
</tbody>
</table>

### Playlist

* url format

<pre><code>https://app.straas.net/[account_id]/playlists/[playlist_id]
</code></pre>

* Embed html example

<pre><code class="lang-html"><span class="hljs-tag">&lt;<span class="hljs-name">iframe</span> <span class="hljs-attr">frameborder</span>=<span class="hljs-string">"0"</span> <span class="hljs-attr">allowfullscreen</span>=<span class="hljs-string">"allowfullscreen"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"940"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"360"</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"https://app.straas.net/straas-dev/playlists/v5WchcLs?autoplay=1&amp;loop=1&amp;menu=1"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">iframe</span>&gt;</span>
</code></pre>

* Params

<table>
<thead>
<tr>
<th>Name</th>
<th>Value</th>
<th>Meaning</th>
<th>Mandatory</th>
<th>Note</th>
</tr>
</thead>
<tbody>
<tr>
<td>autoplay</td>
<td>[1, 0]</td>
<td>If set to 1, playlist will autoplay</td>
<td>no</td>
<td>default 0 (false)</td>
</tr>
<tr>
<td>loop</td>
<td>[1, 0]</td>
<td>If set to 1, playlist will loop</td>
<td>no</td>
<td>default 0 (false)</td>
</tr>
<tr>
<td>menu</td>
<td>[1, 0]</td>
<td>If set to 1, it will show playlist menu</td>
<td>no</td>
<td>default 1 (true)</td>
</tr>
</tbody>
</table>

### Live

* url format

<pre><code>https://app.straas.net/[account_id]/lives/[live_id]
</code></pre>

* Embed html example

<pre><code class="lang-html"><span class="hljs-tag">&lt;<span class="hljs-name">iframe</span> <span class="hljs-attr">frameborder</span>=<span class="hljs-string">"0"</span> <span class="hljs-attr">allowfullscreen</span>=<span class="hljs-string">"allowfullscreen"</span> <span class="hljs-attr">width</span>=<span class="hljs-string">"940"</span> <span class="hljs-attr">height</span>=<span class="hljs-string">"360"</span> <span class="hljs-attr">src</span>=<span class="hljs-string">"https://app.straas.net/straas-dev/lives/v5WabcLs?autoplay=1"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">iframe</span>&gt;</span>
</code></pre>

* Params

<table>
<thead>
<tr>
<th>Name</th>
<th>Value</th>
<th>Meaning</th>
<th>Mandatory</th>
<th>Note</th>
</tr>
</thead>
<tbody>
<tr>
<td>autoplay</td>
<td>[1, 0]</td>
<td>If set to 1, playlist will autoplay</td>
<td>no</td>
<td>default 0 (false)</td>
</tr>
</tbody>
</table>