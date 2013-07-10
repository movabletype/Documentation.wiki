# Trackbacks: get

Retrieve a single trackback by its ID.

Authorization is required if the trackback status is "unpublished". If the trackback status is  "published", then this method can be called without authorization.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}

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
<tr>
<td> trackback_id  </td>
<td> unsigned integer </td>
<td> The trackback ID.</td>
</tr>
</tbody>
</table>

#### Query Parameters
Not available.

#### Request Body
Do not supply a request body.

## Response
If successful, this method will return an [Trackbacks](data-api-resource-trackbacks) resource as the response body.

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
<td> Do not have permission to retrieve the requested trackback. </td>
</tr>
<tr>
<td> 404 </td>
<td> trackback (or site) not found </td>
</tr>
</tbody>
</table>
