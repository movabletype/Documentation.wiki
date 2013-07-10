# Blogs: listByUser

Retrieve a list of blogs by user.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/users/{user_id}/sites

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
<td> user_id   </td>
<td> unsigned integer / 'me' </td>
<td> The blog ID or the word 'me'  </td>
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
<tr>
<td> limit </td>
<td> unsigned integer </td>
<td> This is an optional parameter. Maximum number of blogs to retrieve. Default is 25. </td>
</tr>
<tr>
<td> offset </td>
<td> unsigned integer </td>
<td> This is an optional parameter. 0-indexed offset. Default is 0.</td>
</tr>
<tr>
<td> sortBy </td>
<td> string </td>
<td> This is an optional parameter.
<dl>
<dt> name </dt>
<dd> (default) Sort by the name of each blogs. </dd>
<dt> created_on </dt>
<dd> Sort by the created time of each blogs. </dd>
</dl>
</td>
</tr>
<tr>
<td> sortOrder </td>
<td> string </td>
<td> This is an optional parameter.
<dl>
<dt> ascend </dt>
<dd> (default) Return blogs in ascending order. For the date, it means from oldest to newset.</dd>
<dt> descend </dt>
<dd> Return blogs in descending order. For the date, it means from newest to oldest.</dd>
</dl>
</td>
</tr>
<tr>
<td> includeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of blogs to include to result. </td>
</tr>
<tr>
<td> excludeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of blogs to exclude from result. </td>
</tr>
<td> fields </td>
<td> string </td>
<td> This is an optional parameter. the field list to retrieve as part of the <a href="data-api-resource-blogs">Blogs</a> resource. That list should be separated by comma. If this parameter is not specified, All fields will be returned.</td>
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
<td> The total number of blogs found. </td>
</tr>
<tr>
<td> items </td>
<td> ARRAY </td>
<td> An array of <a href="data-api-resource-blogs">Blogs</a> resource. The list will sorted descending by blog name. </td>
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
<td> Do not have permission to retrieve the list of blogs. </td>
</tr>
<tr>
<td> 404 </td>
<td> User not found </td>
</tr>
</tbody>
</table>
