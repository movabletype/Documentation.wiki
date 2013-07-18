# Authentication: authentication

Create new session and access token. This is like login.


## Request

### HTTP Request
This method accepts POST only.

    POST https://your-host/your-mt-api.cgi/v1/authentication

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
<td> username </td>
<td> string </td>
<td> The username to authenticate. </td>
</tr>
<tr>
<td> password </td>
<td> string </td>
<td> The password of the user. </td>
</tr>
<tr>
<td> remember </td>
<td> boolean </td>
<td> If true (generally, "1" is specified.), a new session will be created as a persistent session. If you want to specify false, you can pass "" or "0" to this parameter.</td>
</tr>
<tr>
<td> clientId </td>
<td> string </td>
<td> This is not required if you specify session id via "X-MT-Authorization" request header. You can create new access token if you have a session id related to this clientId, although you do not have an access token. </td>
</tr>
<tr>
<td> mtDataApiLoginMagicToken </td>
<td> string </td>
<td> This is not required if you authenticate except via browser. If this parameter is passed and valid the MT will set cookie in order to start a session. </td>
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
<td> sessionId </td>
<td> string </td>
<td> Session ID. This value is included only when mtDataApiLoginMagicToken is not passed. If mtDataApiLoginMagicToken is passed (and is valid value), sessionId is stored in httponly-cookie. </td>
</tr>
<tr>
<td> accessToken </td>
<td> string </td>
<td> Access token </td>
</tr>
<tr>
<td> expiresIn </td>
<td> unsigned integer </td>
<td> This access token will be invalidated automatically after the number of seconds specified here. </td>
</tr>
<tr>
<td> remember </td>
<td> boolean </td>
<td> If true, a new session has been created as a persistent session. </td>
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
<tr>
<td> 401 </td>
<td> Invalid login </td>
</tr>
</tbody>
</table>

## Example

    POST /mt-api.cgi/v1/authentication
    Host: www.example.com

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...