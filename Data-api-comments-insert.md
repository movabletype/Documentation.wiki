# Comments: insert

Create a new comment on an entry.

Authorization is required.

## Request

### HTTP Request
This method accepts POST only.

    POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/comments

### Parameters

#### Method Parameters
<table>
<thead>
<tr>
<th> Parameter </th>
<th> Type             </th>
<th> Description  </th>
</tr>
</thead>
<tbody>
<tr>
<td> blog_id   </td>
<td> unsigned integer </td>
<td> The blog ID. </td>
</tr>
<tr>
<td> comment_id  </td>
<td> unsigned integer </td>
<td> The entry ID.</td>
</tr>
</tbody>
</table>

#### Query Parameters
Not available.

#### Request Body
<table>
<thead>
<tr>
<th> Parameter </th>
<th> Type             </th>
<th> Description  </th>
</tr>
</thead>
<tbody>
<tr>
<td> comment </td>
<td> <a href="data-api-resource-comments">Comments</a> (JSON) </td>
<td> A <a href="data-api-resource-comments">Comments</a> resource for new comment. </td>
</tr>
</tbody>
</table>

## Response
If successful, this method will return an [Comments](data-api-resource-comments) resource as the response body.

### Status Code
<table>
<thead>
<tr>
<th> Code </th>
<th> Description </th>
</tr>
</thead>
<tbody>
<tr>
<td> 200 </td>
<td> no error </td>
</tr>
<tr>
<td> 403 </td>
<td> Do not have permission to retrieve the requested comment. </td>
</tr>
<tr>
<td> 404 </td>
<td> Entry (or site) not found </td>
</tr>
</tbody>
</table>