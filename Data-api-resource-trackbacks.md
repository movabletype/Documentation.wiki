<h1>Trackbacks resource</h1>

<table>
<thead>
<tr>
<th> Property Name </th>
<th> Type </th>
<th> Data Type </th>
<th> Database Column </th>
<th> Private </th>
<th> Read Only </th>
<th> Description </th>
</tr>
</thead>
<tbody>
<tr>
<td> blog </td>
<td> Object </td>
<td> Blogs </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The blog of this trackback. </td>
</tr>
<tr>
<td> <em>blog</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_blog.blog_id </td>
<td> </td>
<td> Y </td>
<td> The ID of the blog that contains this trackback. </td>
</tr>
<tr>
<td> entry </td>
<td> Object </td>
<td> Entries </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The container entry for this trackback. </td>
</tr>
<tr>
<td> <em>entry</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_entry.entry_id </td>
<td> </td>
<td> Y </td>
<td> The ID of container entry. </td>
</tr>
<tr>
<td> id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_tbping.tbping_id </td>
<td> </td>
<td> Y </td>
<td> The ID of this trackback. </td>
</tr>
<tr>
<td> date </td>
<td> value </td>
<td> iso 8601 datetime </td>
<td> mt_tbping.tbping_created_on </td>
<td> </td>
<td> Y </td>
<td> The received date of this trackback. </td>
</tr>
<tr>
<td> title </td>
<td> value </td>
<td> string </td>
<td> mt_tbping.tbping_title </td>
<td> </td>
<td> Y </td>
<td> The title of this trackback. </td>
</tr>
<tr>
<td> excerpt </td>
<td> value </td>
<td> string </td>
<td> mt_tbping.tbping_excerpt </td>
<td> </td>
<td> Y </td>
<td> The excerpt text of this trackback. </td>
</tr>
<tr>
<td> blogName </td>
<td> value </td>
<td> string </td>
<td> mt_tbping.tbping_blog_name </td>
<td> </td>
<td> Y </td>
<td> The site name that sent this trackback. </td>
</tr>
<tr>
<td> url </td>
<td> value </td>
<td> string </td>
<td> mt_tbping.tbping_source_url </td>
<td> </td>
<td> Y </td>
<td> The URL of the remote resource that the TrackBack ping sent. </td>
</tr>
<tr>
<td> ip </td>
<td> value </td>
<td> string </td>
<td> mt_tbping.tbping_ip </td>
<td> </td>
<td> Y </td>
<td> The IP (Internet Protocol) network address the TrackBack ping was sentfrom. </td>
</tr>
<tr>
<td> updatable </td>
<td> value </td>
<td> boolean </td>
<td> </td>
<td> </td>
<td> </td>
<td> <dl><dt>true</dt><dd>The user who accessed can update this trackback ping.</dd><dt>false</dt><dd>The user who accessed cannot update this trackback ping.</dd></dl> </td>
</tr>
</tbody>
</table>


## Example

<pre><code>{
  "blog" : {
    "id" : 1
  },
  "entry" : {
    "id" : 1
  },
  "id" : 1,
  "date" : "2013-01-11T12:48:12+09:00",
  "title" : "Trackback entry",
  "excerpt" : "blah blah blah",
  "blogName" : "Sent from",
  "url" : "http://example.com/blog/trackback.html",
  "ip" : "10.11.12.13",
  "updatable": true
}
</code></pre>