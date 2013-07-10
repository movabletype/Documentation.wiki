# Authentication: token

Create new access token related to current session.

In order to create new access token,  in the case of a web browser, it is necessary to create session via authentication endpoints beforehand.

In the case of other than a browser, it is necessary to send a sessionId that is retrieved via authentication endpoints in MTAuth request header.

    MTAuth sessionId={retrieved sessionId}


## Request

### HTTP Request
This method accepts POST only.

    POST https://your-host/your-mt-api.cgi/v1/token

### Parameters

#### Method Parameters

Not available.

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
<td> clientId </td>
<td> string </td>
<td> This is not required if you specify session id via "X-MT-Authorization" request header. You can create new access token if you have a session id related to this clientId, although you do not have an access token. </td>
</tr>
</tbody>
</table>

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
<td> access_token </td>
<td> string </td>
<td> Access token </td>
</tr>
<tr>
<td> expires_in </td>
<td> unsigned integer </td>
<td> This access token will be invalidated automatically after the number of seconds specified here. </td>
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

    POST /mt-api.cgi/v1/token
    Host: www.example.com
    X-MT-Authorization: MTAuth=xxxxxxxxxxxxxxxxxxxxxxxx

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
