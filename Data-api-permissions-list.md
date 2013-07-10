# Permissions: permissions

Retrieve a list of permissions for a user.

Authorization is required and can specify only 'me' (or user's own user ID) except for a super user.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/users/{user_id}/permissions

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
<td> blogIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of blogs to retrieve. </td>
</tr>
</tbody>
</table>

#### Request Body
Do not supply a request body.

## Response
If successful, this method will return an [Permissions](data-api-resource-permissions) resource as the response body.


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
<td> Do not have permission to retrieve the requested user's permissions. </td>
</tr>
<tr>
<td> 404 </td>
<td> User not found </td>
</tr>
</tbody>
</table>
