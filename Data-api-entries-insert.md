# Entries: insert

Create a new entry.

Authorization is required.


## Request

### HTTP Request
This method accepts POST only.

    POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries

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
<td> entry   </td>
<td> <a href="https://github.com/movabletype/Documentation/wiki/data-api-resource-entries">Entries</a> (JSON) </td>
<td> An <a href="https://github.com/movabletype/Documentation/wiki/data-api-resource-entries">Entries</a> resource for new entry. </td>
</tr>
</tbody>
</table>

## Response
If successful, this method will return an [Entries](data-appi-resource-entries) resource as the response body.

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
<td> Authentication requires </td>
</tr>
<tr>
<td> 403 </td>
<td> Do not have permission to create an entry. </td>
</tr>
<tr>
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>