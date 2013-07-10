# Users: update

Update user data.

Authorization is required.


## Request

### HTTP Request
This method accepts PUT and POST with __method=PUT.

    PUT https://your-host/your-mt-api.cgi/v1/users/{user_id}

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
<td> user_id   </td>
<td> unsigned integer </td>
<td> The user ID or the word 'me'. </td>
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
<th> Type </th>
<th> Description </th>
</tr>
</thead>
<tbody>
<tr>
<td> __method   </td>
<td> string </td>
<td> This is not required but if request method is 'POST', should be set as 'PUT' </td>
</tr>
<tr>
<td> user   </td>
<td> <a href="data-api-resource-users">Users</a> (JSON) </td>
<td> An <a href="data-api-resource-users">Users</a> resource for update. </td>
</tr>
</tbody>
</table>

## Response
If successful, this method will return an [Users](data-api-resource-users) resource as the response body.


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
<td> Do not have permission to update the requested user. </td>
</tr>
<tr>
<td> 404 </td>
<td> User not found </td>
</tr>
<tr>
<td> 405 </td>
<td> Request method is not 'PUT' or 'POST' with '__method=PUT' </td>
</tbody>
</table>
