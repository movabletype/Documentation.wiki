# Authentication: revokeToken

Invalidate current access token. This is not logout. If the browser has active session id, new access token can be obtained easily.

Authorization is required.


## Request

### HTTP Request
This method accepts DELETE and POST with __method=DELETE.

    DELETE https://your-host/your-mt-api.cgi/v1/token

### Parameters

#### Method Parameters

Not available.

#### Query Parameters

Not available.

#### Request Body
Do not supply a request body.

## Response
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
<td> status </td>
<td> string </td>
<td> The value of this parameter is always "success". </td>
</tr>
</tbody>
</table>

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
</tbody>
</table>

## Example

    DELETE /mt-api.cgi/v1/token
    Host: www.example.com
    X-MT-Authorization: MTAuth=xxxxxxxxxxxxxxxxxxxxxxxx

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
