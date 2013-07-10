# System: listEndpoints

Retrieve a list of endpoints.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/endpoints

### Parameters

#### Method Parameters
Not available.

#### Query Parameters
<table>
<thead>
<tr>
<td> includeComponents </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of components (a.k.a plugin) to include to result. </td>
</tr>
<tr>
<td> excludeComponents </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of components (a.k.a plugin) to exclude from result. </td>
</tr>
</tbody>
</table>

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
<td> totalResults </td>
<td> unsigned integer </td>
<td> The total number of endpoints found. </td>
</tr>
<tr>
<td> items </td>
<td> ARRAY </td>
<td> An array of <a href="data-api-resource-endpoints">Endpoints</a> resource.</td>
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
<td> 403 </td>
<td> Do not have permission to retrieve the list of trackbacks. </td>
</tr>
<tr>
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>
