# Authentication: authorization

Return authorization(login) form as HTML.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/authorization

### Parameters

#### Method Parameters

Not available.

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
<td> redirectUrl </td>
<td> string </td>
<td> This is required. When you succeed in login, you are redirected to the redirectUrl with "#_login". 
</td>
</tr>
<tr>
<td> clientId </td>
<td> string </td>
<td> This is required. the client ID of the application.</td>
</tr>
</tbody>
</table>

#### Request Body

Do not supply a request body.


## Response

authorization(login) form as HTML.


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

    POST /mt-api.cgi/v1/authorization
    Host: www.example.com

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
