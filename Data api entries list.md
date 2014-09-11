# Entries: list

Retrieve a list of entries.

Authorization is required if want to include unpublished entries.

## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries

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
<td> search </td>
<td> string </td>
<td> This is an optional parameter. Search query.</td>
</tr>
<tr>
<td> searchFields </td>
<td> string </td>
<td> This is an optional parameter. The comma separated field name list to search. Default is 'title,body,more,keywords,excerpt,basename'</td>
</tr>
<tr>
<td> status </td>
<td> string </td>
<td> This is an optional parameter. Filter by status.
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
<tr>
<td> limit </td>
<td> unsigned integer </td>
<td> This is an optional parameter. Maximum number of entries to retrieve. Default is 10. </td>
</tr>
<tr>
<td> offset </td>
<td> unsigned integer </td>
<td> This is an optional parameter. 0-indexed offset. Default is 0.</td>
</tr>
<tr>
<td> includeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of entries to include to result. </td>
</tr>
<tr>
<td> excludeIds </td>
<td> string </td>
<td> This is an optional parameter. The comma separated ID list of entries to exclude from result. </td>
</tr>
<tr>
<td> sortBy </td>
<td> string </td>
<td> This is an optional parameter.
<dl>
<dt> authored_on </dt>
<dd> (default) Sort by the Published time of each entries. </dd>
<dt> title </dt>
<dd> Sort by the title of each entries. </dd>
<dt> created_on </dt>
<dd> Sort by the created time of each entries. </dd>
<dt> modified_on </dt>
<dd> Sort by the modified time of each entries. </dd>
</dl>
</td>
</tr>
<tr>
<td> sortOrder </td>
<td> string </td>
<td> This is an optional parameter.
<dl>
<dt> descend </dt>
<dd> (default) Return entries in descending order. For the date, it means from newest to oldest.</dd>
<dt> ascend </dt>
<dd> Return entries in ascending order. For the date, it means from oldest to newset.</dd>
</dl>
</td>
</tr>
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
<td> The field list to retrieve as part of the Entries resource. That list should be separated by comma. If this parameter is not specified, All fields will be returned. </td>
</tr>
</tbody>
</table>


##### Text Search

###### Example of queries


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
<td> The total number of entries found that by the request. </td>
</tr>
<tr>
<td> items </td>
<td> ARRAY </td>
<td> An array of <a href="data-api-resource-entries">Entries</a> resource. </td>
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
<td> Do not have permission to retrieve the list of entries. </td>
</tr>
<tr>
<td> 404 </td>
<td> Site not found </td>
</tr>
</tbody>
</table>
