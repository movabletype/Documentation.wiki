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
<td> The blog of this category. </td>
</tr>
<tr>
<td> <em>blog</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_blog.blog_id </td>
<td> </td>
<td> Y </td>
<td> The ID of the blog that contains this category. </td>
</tr>
<tr>
<td> id </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_category.category_id </td>
<td> </td>
<td> Y </td>
<td> The ID of this category. </td>
</tr>
<tr>
<td> class </td>
<td> value </td>
<td> string </td>
<td> mt_category.category_class </td>
<td> </td>
<td> Y </td>
<td> The object class for this category. </td>
</tr>
<tr>
<td> label </td>
<td> value </td>
<td> string </td>
<td> mt_category.category_label </td>
<td> </td>
<td> </td>
<td> The label of this category. </td>
</tr>
<tr>
<td> description </td>
<td> value </td>
<td> string </td>
<td> mt_category.category_description </td>
<td> </td>
<td> </td>
<td> The description of this category. </td>
</tr>
<tr>
<td> parent </td>
<td> value </td>
<td> unsigned integer </td>
<td> mt_category.category_parent </td>
<td> </td>
<td> Y </td>
<td> The ID of the parent category for this category. </td>
</tr>
<tr>
<td> basename </td>
<td> value </td>
<td> string </td>
<td> mt_category.category_basename </td>
<td> </td>
<td> </td>
<td> The basename for this category. </td>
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


##Example

<pre><code>{
  "customFields" : [
    {
      "basename" : "cf_flag",
      "value" : "1"
    }
  ],
  "blog" : {
    "id" : 1
  },
  "class" : "category",
  "label" : "News",
  "description" : "This category includes news release.",
  "parent" : 1,
  "basename" : "news"
}
</code></pre>
