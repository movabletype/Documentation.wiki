# Entries: get

Retrieve a single entry by its ID.

Authorization is required if the entry status is "unpublished". If the entry status is  "published", then this method can be called without authorization.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}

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
<td> entry_id  </td>
<td> unsigned integer </td>
<td> The entry ID.</td>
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
<td> maxComments </td>
<td> unsigned integer </td>
<td> This is an optional parameter. Maximum number of comments to retrieve as part of the Entries resource. If this parameter is not supplied, no comments will be  returned.</td>
</tr>
<tr>
<td> maxTrackbacks </td>
<td> unsigned integer </td>
<td> This is an optional parameter. Maximum number of received trackbacks to retrieve as part of the Entries resource. If this parameter is not supplied, no trackbacks will be  returned. </td>
</tr>
<tr>
<td> fields </td>
<td> string </td>
<td> This is an optional parameter. The field list to retrieve as part of the Entries resource. That list should be separated by commma. If this parameter is not specified, All fields will be returned.  </td>
</tr>
</tbody>
</table>

#### Request Body
Do not supply a request body.

## Response
If successful, this method will return an [Entries](data-api-resource-entries) resource as the response body.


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
<td> Do not have permission to retrieve the requested entry. </td>
</tr>
<tr>
<td> 404 </td>
<td> Entry (or site) not found </td>
</tr>
</tbody>
</table>
