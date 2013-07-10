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
<td> date </td>
<td> value </td>
<td> iso 8601 date </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The date of the target. The format is "YYYY-MM-DD". </td>
</tr>
<tr>
<td> pageviews </td>
<td> value </td>
<td> unsigned int </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The pageviews for the path. This property exists only if the metrics to retrieve is "pageviews" </td>
</tr>
<tr>
<td> visits </td>
<td> value </td>
<td> unsigned int </td>
<td> </td>
<td> </td>
<td> Y </td>
<td> The visits for the path. This property exists only if the metrics to retrieve is "visits" </td>
</tr>
</tbody>
</table>

## Example

### Pageviews
<pre><code>{
  "date": "2013-04-24",
  "pageviews": "92"
}
</code></pre>

### Visits
<pre><code>{
  "date": "2013-04-24",
  "visits": "92"
}
</code></pre>
