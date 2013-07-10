# Users: get

Retrieve a single user by its ID.

Authorization is required if you want to retrieve private elemethe.

## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/users/{user_id}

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
<td> fields </td>
<td> string </td>
<td> This is an optional parameter. The field list to retrieve as part of the <a href="data-api-resource-blogs">Blogs</a> resource. That list should be separated by comma. If this parameter is not specified, All fields will be returned. See <a href="detail-for-fields.html">here</a> for more information how to specify. </td>
</tr>
</tbody>
</table>

#### Request Body
Do not supply a request body.

## Response
If successful, this method will return an [Users](data-api-resource-blogs) resource as the response body.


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
<td> Do not have permission to retrieve the requested user. </td>
</tr>
<tr>
<td> 404 </td>
<td> User not found </td>
</tr>
</tbody>
</table>
