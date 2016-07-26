# Get Started

This section will introduce how to use Straas iframe Embedded Player, it's easy to play three types of Strass stream：[Video](#Video), [Playlist](#Playlist), [Live](#Live)

## Video<a name="Video"></a>

* **url format**

<pre><code class="lang-link">https://app.straas.net/[account_id]/videos/[video_id]
</code></pre>

* **Embedded html example**

```js
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="640" height="360" src="https://app.straas.net/straas-dev/videos/zKhrsFP6?autoplay=1&loop=1"></iframe>
```

In this example, account_id is "straas-dev", video_id is "zKhrsFP6".

Attribute src include two query parameters：autoplay and loop. That means it will auto play this VOD when load the iframe and always loop the VOD.

* **Params**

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

## Playlist<a name="Playlist"></a>

* **url format**

<pre><code>https://app.straas.net/[account_id]/playlists/[playlist_id]
</code></pre>

* **Embedded html example**

```js
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="940" height="360" src="https://app.straas.net/straas-dev/playlists/v5WchcLs?autoplay=1&loop=1&menu=1"></iframe>
```

In this example, attribute src has a new parameter in query: menu.
It means show playlist menu when value is 1.

* **Params**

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

## Live<a name="Live"></a>

* **url format**

<pre><code>https://app.straas.net/[account_id]/lives/[live_id]
</code></pre>

* **Embedded html example**

```js
<iframe frameborder="0" allowfullscreen="allowfullscreen" width="940" height="360" src="https://app.straas.net/straas-dev/lives/v5WabcLs?autoplay=1"></iframe>
```

* **Params**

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