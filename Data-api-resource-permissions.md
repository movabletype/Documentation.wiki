<h1>Permissions  resource</h1>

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
<td> The blog of this permission. If the scope of this permission is system, this value is null.</td>
</tr>
<tr>
<td> <em>blog</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_blog.blog_id </td>
<td> </td>
<td> Y </td>
<td> The ID of the blog that contains this permission. </td>
</tr>
<tr>
<td> permissions </td>
<td> ARRAY </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> A list of permissions list. This list has excluded permissions specified by 'permission_restrictions'.</td>
</tr>
<tr>
</tbody>
</table>


## Example

### System scope

<pre><code>{
  "blog": null,
  "permissions": [
    "administer",
    "create_blog",
    "create_website",
    "edit_templates",
    "manage_plugins",
    "view_log"
  ]
}</code></pre>

### Blog scope

<pre><code>{
  "blog": {
    "id": "2"
  },
  "permissions": [
    "create_post"
  ]
}</code></pre>