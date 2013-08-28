# Statistics: getProvider

Retrieve a current effective provider.

Authorization is required.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/provider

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
</tbody>
</table>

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
<td> id </td>
<td> string </td>
<td> If any provider has been set up, this value is the ID of that provider. If any provider has not been set up yet, this value is null. </td>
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

    GET /mt-api.cgi/v1/sites/1/stats/provider

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
