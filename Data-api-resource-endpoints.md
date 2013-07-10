<h1>Endpoints resource</h1>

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
<td> component </td>
<td> Object </td>
<td> </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The component (a.k.a plugin) of this endpoint. </td>
</tr>
<tr>
<td> <em>component</em>.id </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The ID of the component that contains this endpoint. </td>
</tr>
<tr>
<td> <em>component</em>.name </td>
<td> value </td>
<td> string </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The name of the component that contains this endpoint. </td>
</tr>
<tr>
<td> id </td>
<td> value </td>
<td> string </td>
<td>  </td>
<td> </td>
<td> Y </td>
<td> The id of this endpoint. </td>
</tr>
<tr>
<td> route </td>
<td> value </td>
<td> string </td>
<td>  </td>
<td> </td>
<td> Y </td>
<td> The route of this endpoint.  </td>
</tr>
<tr>
<td> verb </td>
<td> value </td>
<td> string </td>
<td>  </td>
<td> </td>
<td> Y </td>
<td> The verb of this endpoint.  </td>
</tr>
<tr>
<td> version </td>
<td> value </td>
<td> string </td>
<td>  </td>
<td> </td>
<td> Y </td>
<td> The version of this endpoint.  </td>
</tr>
<tr>
<td> format </td>
<td> value </td>
<td> string </td>
<td>  </td>
<td> </td>
<td> Y </td>
<td> The format of this endpoint.  </td>
</tr>
<tr>
<td> resources </td>
<td> value </td>
<td> string </td>
<td>  </td>
<td> </td>
<td> Y </td>
<td> The resources date of this trackback. </td>
</tr>
</tbody>
</table>


## Example

<pre><code>{
  "route": "/sites/:site_id/comments/:comment_id",
  "id": "update_comment",
  "verb": "PUT",
  "version": 1,
  "component": {
    "id": "core",
    "name": "Core"
  },
  "format": "html",
  "resources": [
    "comment"
  ]
}
</code></pre>