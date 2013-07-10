# Trackbacks: delete

Delete a trackbacks.

Authorization is required.


## Request

### HTTP Request
This method accepts DELETE and POST with __method=DELETE.

    DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}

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
<td> trackbacks_id  </td>
<td> unsigned integer </td>
<td> The trackbacks ID.</td>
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
<td> This is not required but if request method is 'POST', should be set as 'DELETE' </td>
</tr>
</tbody>
</table>
## Response
If successful, this method will return deleted [Trackbacks](data-api-resource-trackbacks) resource as the response body.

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
<td> Do not have permission to delete the requested trackbacks. </td>
</tr>
<tr>
<td> 404 </td>
<td> Trackbacks (or site) not found </td>
</tr>
<tr>
<td> 405 </td>
<td> Request method is not 'DELETE' or 'POST' with '__method=DELETE'</td>
</tr>
</tbody>
</table>
