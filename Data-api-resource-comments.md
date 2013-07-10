<h1>Comments resource</h1>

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
<td> author </td>
<td> Object </td>
<td> Users </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The commenter of this comment. </td>
</tr>
<tr>
<td> <em>author</em>.id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_comment.comment_commenter_id </td>
<td> Y </td>
<td> Y </td>
<td> The ID of this commenter. If commenter is not a registerd user, this field is empty.</td>
</tr>
<tr>
<td> <em>author</em>.displayName </td>
<td> value </td>
<td> string </td>
<td> mt_comment.comment_author  </td>
<td> </td>
<td> Y </td>
<td> The display name of this commenter. </td>
</tr>
<tr>
<td> <em>author</em>.userpicUrl </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The URL of this commenter's userpic. The userpic will be made by UserpicThumbnailSize and UserpicAllowRect settings. If a commenter is not a registered user or a commenter does not set own userpic, will be returned empty string. </td>
</tr>
<tr>
<td> entry </td>
<td> Object </td>
<td> Entries </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The container entry of this comment. </td>
</tr>
<tr>
<td> <em>entry</em>.id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_entry.entry_id </td>
<td> </td>
<td> Y </td>
<td> The ID of the entry that contains this comment. </td>
</tr>
<tr>
<td> blog </td>
<td> Object </td>
<td> Blogs </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The blog of this comment. </td>
</tr>
<tr>
<td> <em>blog</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_blog.blog_id </td>
<td> </td>
<td> Y </td>
<td> The ID of the blog that contains this comment. </td>
</tr>
<tr>
<td> id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_comment.comment_id </td>
<td> </td>
<td> Y </td>
<td> The ID of this comment. </td>
</tr>
<tr>
<td> date </td>
<td> value </td>
<td> iso 8601 datetime </td>
<td> mt_comment.comment_created_on </td>
<td> </td>
<td> Y </td>
<td> The creation time for this comment. </td>
</tr>
<tr>
<td> body </td>
<td> value </td>
<td> string </td>
<td> mt_comment.comment_text </td>
<td> </td>
<td> </td>
<td> The contents of this comment. </td>
</tr>
<tr>
<td> link </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The permalink for this comment. </td>
</tr>
<tr>
<td> parent </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_comment.comment_parent_id </td>
<td> </td>
<td> </td>
<td> The ID of the parent of this comment. If this comment is not a reply, will be returned 0. </td>
</tr>
<tr>
<td> status </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> </td>
<td> The publishing status of this comment. <dl><dt> Approved </dt><dd> This comment has been approved.<br/>In the database, comment_visible = 1 and comment_junk_status = 1.<dt> Pending </dt><dd> This comment has not been approved.<br/>In the database, comment_visible = 0 and comment_junk_status = 1.<dt> Spam </dt><dd> This comment has been marked as Spam.<br/>In the database, comment_visible = 0 and comment_junk_status = -1.</dl> </td>
</tr>
<tr>
<td> updatable </td>
<td> value </td>
<td> boolean </td>
<td> </td>
<td> </td>
<td> </td>
<td> <dl><dt>true</dt><dd>The user who accessed can update this comment.</dd><dt>false</dt><dd>The user who accessed cannot update this comment.</dd></dl> </td>
</tr>
<tr>
<td> customFields </td>
<td> ARRAY </td>
<td> CustomFields </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of customfields data for this comment. </td>
</tr>
<tr>
<td> <em>customFields</em>.basename </td>
<td> value </td>
<td> string </td>
<td> mt_field.field_basename </td>
<td> </td>
<td> </td>
<td> The basename of this customfield. </td>
</tr>
<tr>
<td> <em>customFields</em>.value </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> </td>
<td> The value of this customfield. </td>
</tr>
</tbody>
</table>


## Example

<pre><code>{
  "author" : {
    "id" : 1,
    "displayName" : "Yuji Takayama",
    "userpicUrl" : "http://host.domain/mt-static/support/assets_c/userpics/userpic-1-32x32.png"
  },
  "entry" : {
    "id" : 1
  },
  "blog" : {
    "id" : 1
  },
  "id" : 2,
  "date" : "2013-01-11T12:48:12+09:00",
  "body" : "This is a test comment.\nHe he he",
  "link" : "http://host.domain/blog/2012/01/entry.html#comment-2",
  "parent" : 1,
  "status" : "Approved",
  "updatable": true,
  "customFields" : {
    "items" : [
      {
        "basename" : "cf_fields_1",
        "value" : "Test data"
      },
      {
        "basename" : "cf_field_2",
        "value" : "Test data 2"
      }
    ]
  }
}
</code></pre>