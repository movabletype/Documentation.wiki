<h1>Entries resource</h1>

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
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The author of this entry. </td>
</tr>
<tr>
<td> <em>author</em>.id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_author.author_id </td>
<td> Y </td>
<td> Y </td>
<td> The ID of this entry creator. </td>
</tr>
<tr>
<td> <em>author</em>.displayName </td>
<td> value </td>
<td> string </td>
<td> mt_author.nickame </td>
<td> </td>
<td> Y </td>
<td> The display name of this entry creator. </td>
</tr>
<tr>
<td> <em>author</em>.userpicUrl </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The URL of this entry creator's userpic. The userpic will be made by UserpicThumbnailSize and UserpicAllowRect settings. If user does not set own userpic, will be returned empty string. </td>
</tr>
<tr>
<td> blog </td>
<td> Object </td>
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The blog of this entry. </td>
</tr>
<tr>
<td> <em>blog</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_blog.blog_id </td>
<td> </td>
<td> Y </td>
<td> The ID of the blog that contains this entry. </td>
</tr>
<tr>
<td> categories </td>
<td> ARRAY </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> A list of categories associated with the entry.<br/>The first element of the array is the primary category. OTHER categories are sorted by label category. </td>
</tr>
<tr>
<td> id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_entry.entry_id </td>
<td> </td>
<td> Y </td>
<td> The ID of this entry. </td>
</tr>
<tr>
<td> class </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_class </td>
<td> </td>
<td> Y </td>
<td> The object class for this entry. </td>
</tr>
<tr>
<td> status </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> </td>
<td> The publishing status text of this entry. <dl><dt>Draft</dt><dd>This entry is saved as draft.<br/>entry_status is 1.</dd><dt>Publish</dt><dd>This entry is published.<br/>entry_status is 2.</dd><dt>Review</dt><dd>This entry is waiting for approval.<br/>entry_status is 3.</dd><dt>Future</dt><dd>This entry is scheduled for future publishing.<br/>entry_status is 4.</dd><dt>Spam</dt><dd>This entry is marked as Spam.<br/>entry_status is 5.</dd></dl></td>
</tr>
<tr>
<td> allowComments </td>
<td> value </td>
<td> boolean </td>
<td> mt_entry.entry_allow_comments </td>
<td> </td>
<td> </td>
<td> <dl><dt>false</dt><dd>This entry does not accepts comments. In the database, this value is 0.</dd><dt>true</dt><dd>This entry accepts comments. In the database, this value is 1.</dd></dl> </td>
</tr>
<tr>
<td> allowTrackbacks </td>
<td> value </td>
<td> boolean </td>
<td> mt_entry.entry_allow_pings </td>
<td> </td>
<td> </td>
<td> <dl><dt>false</dt><dd>This entry does not accepts trackbacks. In the database, this value is 0.</dd><dt>true</dt><dd>This entry accepts trackbacks. In the database, this value is 1.</dd></dl> </td>
</tr>
<tr>
<td> title </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_title </td>
<td> </td>
<td> </td>
<td> The title of this entry. </td>
</tr>
<tr>
<td> body </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_text </td>
<td> </td>
<td> </td>
<td> The contents for this entry. </td>
</tr>
<tr>
<td> more </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_text_more </td>
<td> </td>
<td> </td>
<td> The extended contents for this entry. </td>
</tr>
<tr>
<td> excerpt </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_excerpt </td>
<td> </td>
<td> </td>
<td> The excerpt text for this entry. </td>
</tr>
<tr>
<td> keywords </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_keywords </td>
<td> </td>
<td> </td>
<td> The keywords text for this entry. </td>
</tr>
<tr>
<td> basename </td>
<td> value </td>
<td> string </td>
<td> mt_entry.entry_basename </td>
<td> </td>
<td> </td>
<td> The basename for this entry. </td>
</tr>
<tr>
<td> permalink </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The parmalink URL for this entry. </td>
</tr>
<tr>
<td> pingsSentUrl </td>
<td> ARRAY </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of TrackBack pings sent from this entry. </td>
</tr>
<tr>
<td> date </td>
<td> value </td>
<td> iso 8601 datetime </td>
<td> mt_entry.entry_authored_on </td>
<td> </td>
<td> </td>
<td> The published time for this entry. </td>
</tr>
<tr>
<td> createdDate </td>
<td> value </td>
<td> iso 8601 datetime </td>
<td> mt_entry.entry_created_on </td>
<td> </td>
<td> Y </td>
<td> The created time for this entry. </td>
</tr>
<tr>
<td> modifiedDate </td>
<td> value </td>
<td> iso 8601 datetime </td>
<td> mt_entry.entry_modified_on </td>
<td> </td>
<td> Y </td>
<td> The last modified time for this entry. </td>
</tr>
<tr>
<td> commentCount </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_entry.entry_comment_count </td>
<td> </td>
<td> Y </td>
<td> The number of comments for this entry. </td>
</tr>
<tr>
<td> trackbackCount </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_entry.entry_comment_count </td>
<td> </td>
<td> Y </td>
<td> The number of received trackbacks for this entry. </td>
</tr>
<tr>
<td> comments </td>
<td> ARRAY </td>
<td> <a href="objects-comments.html">Comments</a> </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of comments for this entry. The list is sorted by ID of the comment and The parent ID of the comment. </td>
</tr>
<tr>
<td> trackbacks </td>
<td> ARRAY </td>
<td> <a href="objects-trackbacks.html">Trackbacks</a> </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of received trackbacks for this entry. The list is sorted by the ID of trackback. </td>
</tr>
<tr>
<td> assets </td>
<td> ARRAY </td>
<td> <a href="objects-assets.html">Assets</a> </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of related assets for this entry. </td>
</tr>
<tr>
<td> updatable </td>
<td> value </td>
<td> boolean </td>
<td> </td>
<td> </td>
<td> </td>
<td> <dl><dt>true</dt><dd>The user who accessed can update this entry.</dd><dt>false</dt><dd>The user who accessed cannot update this entry.</dd></dl> </td>
</tr>
<tr>
<td> customFields </td>
<td> ARRAY </td>
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of customfields data for this entry. </td>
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
<tr>
<td> tags </td>
<td> ARRAY </td>
<td> string </td>
<td> </td>
<td> </td>
<td> </td>
<td> The list of entry tags for this entry. </td>
</tr>
</tbody>
</table>


## Example

<pre><code>
{
  "author" : {
    "id" : 1,
    "displayName" : "Yuji Takayama",
    "userpicUrl" : "http://host.domain/mt-static/support/assets_c/userpics/userpic-1-32x32.png"
  },
  "blog" : {
    "id" : 1
  },
  "categories" : [
    "primary cat",
    "secondary/sub",
    "[include/slash]"
  ],
  "id" : 1,
  "class" : "entry",
  "status" : "Publish",
  "allowComments" : true,
  "allowTrackbacks" : true,
  "title" : "This is an entry.",
  "body" : "Foo bar",
  "more" : "blah blah blah",
  "excerpt" : "Foo",
  "keywords" : "some keywords",
  "basename" : "this_is_an_entry",
  "permalink" : "http://host.domain/blog/2012/01/entry.html",
  "pingsSentUrl" : [
    "http://example.com/blog/foo.html"
  ],
  "date" : "2013-01-11T12:48:12+09:00",
  "createdDate" : "2013-01-11T12:48:12+09:00",
  "modifiedDate" : "2013-01-11T12:48:12+09:00",
  "commentCount" : 2,
  "trackbackCount" : 1,
  "comments" : [
    {
      "status" : "Approved",
      "parent" : 2,
      "link" : "http://host.domain/blog/2012/01/entry.html#comment-1",
      "id" : 1,
      "entry" : {
        "id" : 1
      },
      "date" : "2013-01-11T12:48:12+09:00",
      "customFields" : {
        "items" : [
          {
            "value" : "Test data",
            "basename" : "cf_fields_1"
          },
          {
            "value" : "Test data 2",
            "basename" : "cf_field_2"
          }
        ]
      },
      "body" : "This is a test comment.\nHe he he",
      "blog" : {
        "id" : 1
      },
      "author" : {
        "userpicUrl" : "http://host.domain/mt-static/support/assets_c/userpics/userpic-1-32x32.png",
        "displayName" : "Yuji Takayama",
        "id" : 1
      }
    }
  ],
  "trackbacks" : [
    {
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
      "ip" : "10.11.12.13"
    }
  ],
  "assets" : [
    {
      "id" : 1,
      "label" : "Sample Image",
      "description" : "My family portrait.",
      "mimeType" : "",
      "tags" : [
        "photo",
        "portrait"
      ],
      "url" : "http://example.com/images/foo.jpg"
    }
  ],
  "updatable": true,
  "customFields" : [
    {
      "basename" : "cf_flag",
      "value" : "any"
    }
  ],
  "tags" : [
    "news",
    "keyword"
  ]
}
</code></pre>
