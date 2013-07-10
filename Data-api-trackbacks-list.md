# Trackback: list

Retrieve a list of trackbacks.

Authorization is required if want to include unpublished trackbacks.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks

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
<td> limit </td>
<td> unsigned integer </td>
<td> This is an optional parameter. Maximum number of trackbacks to retrieve. Default is 10. </td>
</tr>
<tr>
<td> offset </td>
<td> unsigned integer </td>
<td> This is an optional parameter. 0-indexed offset. Default is 0.</td>
</tr>
<tr>
<td> includeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of trackbacks to include to result. </td>
</tr>
<tr>
<td> excludeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of trackbacks to exclude from result. </td>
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
<td> The total number of trackbacks found. </td>
</tr>
<tr>
<td> items </td>
<td> ARRAY </td>
<td> An array of <a href="data-api-resource-trackbacks">trakcbacks</a> resource. The list will sorted from oldest to newest by received date. </td>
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
