# Blogs: get

Retrieve a single blog by its ID.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/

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
<td> fields </td>
<td> string </td>
<td> This is an optional parameter. The field list to retrieve as part of the Entries resource. If this parameter is not specified, All fields will be returned.</td>
</tr>
</tbody>
</table>

#### Request Body
Do not supply a request body.

## Response
If successful, this method will return an [Blogs](objects-blogs.html) resource as the response body.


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
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>

## Example

    GET /mt-api.cgi/sites/1/entries/1/?maxComments=10
    Host: www.example.com

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
