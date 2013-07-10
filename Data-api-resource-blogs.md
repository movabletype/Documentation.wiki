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
<td> mt_blog.blog_id </td>
<td> </td>
<td> Y </td>
<td> The ID of this site.</td>
</tr>
<tr>
<td>class </td>
<td> value </td>
<td> string </td>
<td> mt_blog_blog_class </td>
<td> </td>
<td> Y </td>
<td> The object class of this site. (blog or website)</td>
</tr>
<tr>
<td>name </td>
<td> value </td>
<td> string </td>
<td> mt_blog.blog_name </td>
<td> </td>
<td> Y </td>
<td> The name of this site.</td>
</tr>
<tr>
<td>description </td>
<td> value </td>
<td> string </td>
<td> mt_blog.blog_description </td>
<td> </td>
<td> Y </td>
<td> The description of this site.</td>
</tr>
<tr>
<td>url </td>
<td> value </td>
<td> string </td>
<td> mt_blog.blog_site_url </td>
<td> </td>
<td> Y </td>
<td> The URL of this site.</td>
</tr>
<tr>
<td>archiveUrl </td>
<td> value </td>
<td> string </td>
<td> mt_blog.blog_archive_url </td>
<td> </td>
<td> Y </td>
<td> The URL for archive of this site.</td>
<td></td>
</tr>
<tr>
<td> customFields </td>
<td> ARRAY </td>
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The list of customfields data for this site. </td>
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
  "name" : "First Blog",
  "id" : 1,
  "description" : "My Personal Blog",
  "url" : "http://example.com/blog/",
  "archiveUrl" : "http://example.com/blog/archives/",
  "class" : "blog"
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
</pre></code>
