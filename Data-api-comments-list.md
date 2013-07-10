# Comments: list

Retrieve a list of comments.

Authorization is required if want to include unpublished comments.

## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments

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
<td> This is an optional parameter. Maximum number of comments to retrieve. Default is 10. </td>
</tr>
<tr>
<td> offset </td>
<td> unsigned integer </td>
<td> This is an optional parameter. 0-indexed offset. Default is 0.</td>
</tr>
<tr>
<td> includeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of comments to include to result. </td>
</tr>
<tr>
<td> excludeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of comments to exclude from result. </td>
</tr>
<tr>
<td> status </td>
<td> string </td>
<td> This is an optional parameter. Filter by status.
<dl>
    <dt>Approved</dt>
    <dd>comment_visible is 1 and comment_junk_status is 1.</dd>
    <dt>Pending</dt>
    <dd>comment_visible is 0 and comment_junk_status is 1.</dd>
    <dt>Spam</dt>
    <dd>comment_junk_status is -1.</dd>
</dl>
</td>
</tr>
<tr>
<td> entryStatus </td>
<td> string </td>
<td> This is an optional parameter. Filter by parent entry's status.
<dl>
    <dt>Draft</dt>
    <dd>entry_status is 1.</dd>
    <dt>Publish</dt>
    <dd>entry_status is 2.</dd>
    <dt>Review</dt>
    <dd>entry_status is 3.</dd>
    <dt>Future</dt>
    <dd>entry_status is 4.</dd>
    <dt>Spam</dt>
    <dd>entry_status is 5.</dd>
</dl>
</td>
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
<td> The total number of comments found. </td>
</tr>
<tr>
<td> items </td>
<td> ARRAY </td>
<td> An array of <a href="data-api-resource-comments">Comments</a> resource. The list will sorted from oldest to newest by comment_id and comment_parent_id. </td>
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
<td> Do not have permission to retrieve the list of comments. </td>
</tr>
<tr>
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>
