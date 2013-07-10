# Statistics: pageviewsForPath

Retrieve pageviews count for each path from provider (e.g. Google Analytics).

Authorization is required.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/path/pageviews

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
<td> startDate </td>
<td> iso 8601 date </td>
<td> This is an required parameter. Start date of data. The format is "YYYY-MM-DD". </td>
</tr>
<tr>
<td> endDate </td>
<td> iso 8601 date </td>
<td> This is an required parameter. End date of data. The format is "YYYY-MM-DD". </td>
</tr>
<tr>
<td> limit </td>
<td> unsigned integer </td>
<td> This is an optional parameter. Maximum number of paths to retrieve. Default is 10. </td>
</tr>
<tr>
<td> offset </td>
<td> string </td>
<td> This is an optional parameter. 0-indexed offset. Default is 0. </td>
</tr>
<tr>
<td> path </td>
<td> string </td>
<td> This is an optional parameter. The target path of data to retrieve. Default is the path of the current site. </td>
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
<td> The total number of paths found that by the requesst. </td>
</tr>
<tr>
<td> items </td>
<td> ARRAY </td>
<td> An array of <a href="data-api-resource-statisticspath">Items for path</a> resource. </td>
</tr>
<tr>
<td> totals </td>
<td> Object </td>
<td> </td>
</tr>
<tr>
<td> totals.pageviews </td>
<td> unsigned integer  </td>
<td> The sum total of the pageviews in the specified period. </td>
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
<td> 404 </td>
<td> Readied provider is not found </td>
</tr>
<tr>
<td> 500 </td>
<td> Error retrieving statistics data: [_1]: [_2] </td>
</tr>
</tbody>
</table>

## Example

    GET /mt-api.cgi/v1/sites/1/stats/path/pageviews?startDate=2013-01-01&endDate=2013-01-31
    Host: www.example.com

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
