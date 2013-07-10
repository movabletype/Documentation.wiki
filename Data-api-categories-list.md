# Categories: list

Retrieve a list of categories.

## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/categories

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
<td> sort_by </td>
<td> string </td>
<td> This is an optional parameter.
<dl>
<dt> user_custom </dt>
<dd> (default) Sort order you specified on the Manage Categories screen. </dd>
<dt> label </dt>
<dd> Sort by the label of each categories. </dd>
</dl>
</td>
</tr>
<tr>
<td> sort_order </td>
<td> string </td>
<td> This is an optional parameter.
<dl>
<dt> ascend </dt>
<dd> (default) Return categories in ascending order.</dd>
<dt> descend </dt>
<dd> Return categories in descending order.</dd>
</dl>
</td>
</tr>
</tbody>
</table>

#### Request Body
Do not supply a request body.

## Response
If successful, this method will return list of [Categories](data-api-resource-categories) resource as the response body.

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
<td> Do not have permission to retrieve the list of categories. </td>
</tr>
<tr>
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>
