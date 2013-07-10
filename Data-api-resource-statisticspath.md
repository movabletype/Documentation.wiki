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
<td>path </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The relative path of the target.</td>
</tr>
<tr>
<td>pageviews </td>
<td> value </td>
<td> unsigned int </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The pageviews for the path. This property exists only if the metrics to retrieve is "pageviews"</td>
</tr>
<tr>
<td>visits </td>
<td> value </td>
<td> unsigned int </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The visits for the path. This property exists only if the metrics to retrieve is "visits"</td>
</tr>
<tr>
<td>archiveType </td>
<td> value </td>
<td> string </td>
<td> mt_fileinfo.fileinfo_archive_type </td>
<td> </td>
<td> Y </td>
<td> The archive type of the path. This property is null if the path is not managed by MT.</td>
</tr>
<tr>
<td>entry </td>
<td> Object </td>
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> This property is null if "archiveType" is not "Individual".</td>
</tr>
<tr>
<td><em>entry</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_entry.entry_id </td>
<td> </td>
<td> Y </td>
<td> The ID of entry.</td>
</tr>
<tr>
<td>author </td>
<td> Object </td>
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> This property is null if "archiveType" is neither "Author" nor "Author-&lowast;".</td>
</tr>
<tr>
<td><em>author</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_author.author_id </td>
<td> </td>
<td> Y </td>
<td> The ID of author.</td>
</tr>
<tr>
<td>category </td>
<td> Object </td>
<td> - </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> This property is null if "archiveType" is neither "Category" nor "Category-&lowast;".</td>
</tr>
<tr>
<td><em>category</em>.id </td>
<td> value </td>
<td> unsigned int </td>
<td> mt_category.category_id </td>
<td> </td>
<td> Y </td>
<td> The ID of category.</td>
</tr>
</tbody>
</table>


## Example

### Pageviews for index page

<pre><code>{
  "path": "/",
  "pageviews": "92",
  "title": "Example Title",
  "archiveType": "index",
  "entry": null,,
  "author": null,
  "category": null
}
</code></pre>


### Pageviews for individual page

<pre><code>{
  "path": "/mt-column/plugin/multiblogext/",
  "pageviews": "62",
  "title": "Example Entry",
  "archiveType": "Individual",
  "entry": {
    "id": "475"
  },
  "author": null,
  "category": null
}
</code></pre>


### Visits for individual page

<pre><code>{
  "path": "/mt-column/plugin/multiblogext/",
  "visits": "62",
  "title": "Example Entry",
  "archiveType": "Individual",
  "entry": {
    "id": "475"
  },
  "author": null,
  "category": null
}
</code></pre>
