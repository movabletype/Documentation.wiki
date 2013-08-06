<table>
<thead>
<tr>
<th>Property Name </th>
<th> Type </th>
<th> Data Type </th>
<th> Database Column </th>
<th> Private </th>
<th> Read Only </th>
<th> Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_author.author_id </td>
<td> Y </td>
<td> Y </td>
<td> The unique ID for this user.</td>
</tr>
<tr>
<td>name </td>
<td> value </td>
<td> string </td>
<td> mt_author.author_name </td>
<td> Y </td>
<td> Y </td>
<td> The login ID for this user. Only system administrator can get other user's name.</td>
</tr>
<tr>
<td>displayName </td>
<td> value </td>
<td> string </td>
<td> mt_author.author_nickname </td>
<td> </td>
<td> </td>
<td> The public display name for this user.</td>
</tr>
<tr>
<td>email </td>
<td> value </td>
<td> string </td>
<td> mt_author.author_email </td>
<td> Y </td>
<td> </td>
<td> The email address for this user.</td>
</tr>
<tr>
<td>url </td>
<td> value </td>
<td> string </td>
<td> mt_author.author_url </td>
<td> </td>
<td> </td>
<td> The web site URL for this user.</td>
</tr>
<tr>
<td>userpicUrl </td>
<td> value </td>
<td> sring </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The profile photo URL for this user. The userpic will be made by UserpicThumbnailSize and UserpicAllowRect settings. If user does not set own userpic, will be returned empty string.</td>
</tr>
<tr>
<td>language </td>
<td> value </td>
<td> string </td>
<td> mt_author.author_preferred_language </td>
<td> </td>
<td> Y </td>
<td> The display language for this user.<dl><dt>Values</dt><dd>de</dd><dd>en-us</dd><dd>es</dd><dd>fr</dd><dd>nl</dd><dd>ja</dd></dl></td>
</tr>
<tr>
<td> updatable </td>
<td> value </td>
<td> boolean </td>
<td> </td>
<td> </td>
<td> </td>
<td> <dl><dt>true</dt><dd>The user who accessed can update this user.</dd><dt>false</dt><dd>The user who accessed cannot update this user.</dd></dl> </td>
</tr>
</tbody>
</table>


## Example
<pre><code>
{
  "id" : 1,
  "name" : "melody",
  "displayName" : "Melody Nelson",
  "email" : "melody@example.com",
  "url" : "http://melody.example.com",
  "userpicUrl" : "http://example.com/support/userpic/user-01-50x50-1.jpg",
  "language" : "ja",
  "updatable": true
}
</pre></code>