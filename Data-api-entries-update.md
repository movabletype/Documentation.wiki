# Entries: update

Update an entry.

Authorization is required.


## Request

### HTTP Request
This method accepts PUT and POST with __method=PUT.

    PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}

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
<td> entry_id  </td>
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
<td> __method   </td>
<td> string </td>
<td> This is not required but if request method is 'POST', should be set as 'PUT' </td>
</tr>
<tr>
<td> entry   </td>
<td> <a href="data-api-resource-entries">Entries</a> (JSON) </td>
<td> An <a href="data-api-resource-entries">Entries</a> resource for update. </td>
</tr>
</tbody>
</table>

## Response
If successful, this method will return an [Entries](data-api-resource-entries) resource as the response body.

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
<td> 401 </td>
<td> Authentication requires </td>
</tr>
<tr>
<td> 403 </td>
<td> Do not have permission to update an entry. </td>
</tr>
<tr>
<td> 404 </td>
<td> Entry (or site) not found. </td>
</tr>
<tr>
<td> 405 </td>
<td> Request method is not 'PUT' or 'POST' with '__method=PUT' </td>
</tr>
</tbody>
</table>
