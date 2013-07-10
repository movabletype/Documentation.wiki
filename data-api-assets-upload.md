# Assets: upload
Upload a file.

Authorization is required.

## Request

### HTTP Request
This method accepts POST only.  
Also, should be set Content-Type as multipart/form-data.

    POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/assets/upload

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
<td> path </td>
<td> string </td>
<td> The upload destination. You can specify the path to the under the site path. </td>
</tr>
<tr>
<td> file </td>
<td> file </td>
<td> The actual file data </td>
</tr>
<tr>
<td> autoRenameIfExists </td>
<td> boolean </td>
<td> If this value is true and the file with the same filename exists, the uploaded file is automatically renamed to the random generated name. Default is false. </td>
</tr>
<tr>
<td> normalizeOrientation </td>
<td> boolean </td>
<td> If this value is true and the uploaded file has a orientation information in Exif, this file's orientation is automatically normalized. Default is true. </td>
</tr>
</tbody>
</table>

## Response
If successful, this method will return an [Assets](data-api-resource-assets) resource as the response body.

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
<td> Do not have permission to upload. </td>
</tr>
<tr>
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>