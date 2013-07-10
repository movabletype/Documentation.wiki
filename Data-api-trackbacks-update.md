# Trackbacks: update

Update a trackbacks.

Authorization is required.


## Request

### HTTP Request
This method accepts PUT and POST with __method=PUT.

    PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}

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
<td> trackback_id  </td>
<td> unsigned integer </td>
<td> The trackback ID.</td>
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
<td> __method   </td>
<td> string </td>
<td> This is not required but if request method is 'POST', should be set as 'PUT' </td>
</tr>
<tr>
<td> trackback   </td>
<td> <a href="data-api-resource-trackbacks">Trackbacks</a> (JSON) </td>
<td> An <a href="data-api-resource-trackbacks">Trackbacks</a> resource for update. </td>
</tr>
</tbody>
</table>

## Response
If successful, this method will return an [Trackbacks](data-api-resource-trackbacks) resource as the response body.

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
<td> Do not have permission to update the requested trackback. </td>
</tr>
<tr>
<td> 404 </td>
<td> Trackback (or site) not found </td>
</tr>
<tr>
<td> 405 </td>
<td> Request method is not 'PUT' or 'POST' with '__method=PUT' </td>
</tr>
</tbody>
</table>
