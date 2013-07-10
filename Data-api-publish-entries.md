# Publish: entries

Rebuild the static archives in relation to specified entries.

Authorization is required.


## Request

### HTTP Request
This method accepts GET only.

    GET https://your-host/your-mt-api.cgi/v1/publish/entries

### Parameters

#### Method Parameters

Not available.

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
<td> ids </td>
<td> string </td>
<td> This is an required parameter. The comma separated ID list of entries to rebuild. </td>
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
<td> status </td>
<td> string </td>
<td> 
The status text of this rebuild. <dl><dt>Rebuilding</dt><dd>Not yet completed.<br />User should start next phase that implies by X-MT-Next-Phase-URL response header.<br>(In JavaScript library, a next phase is started automatically.)</dd><dt>Complete</dt><dd>All the static archives were rebuilded.</dd></dl>
</td>
</tr>
<tr>
<td> startTime </td>
<td> iso 8601 datetime </td>
<td> The time which started rebuilding. </td>
</tr>
<tr>
<td> restIds </td>
<td> string </td>
<td> The comma separated ID list of entries which has not been rebuilt  </td>
</tr>
</tbody>
</table>

### Header
<table>
<thead>
<tr>
<th> Key </th>
<th> Description </th>
</tr>
</thead>
<tbody>
<tr>
<td> X-MT-Next-Phase-URL </td>
<td> If status is "Rebuilding", user should start next phase that implies by this header, manually. <br>(In JavaScript library, a next phase is started automatically.) </td>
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
<td> Do not have permission to publish the requested entry. </td>
</tr>
</tbody>
</table>

## Example

    GET /mt-api.cgi/sites/publish/entries?ids=1,2,3
    Host: www.example.com

    HTTP/1.0 200 OK
    Content-Type: application/json
    Content-length: ...
    X-MT-Next-Phase-URL:/publish/entries?blogId=0&ids=64%2C57%2C8%2C42%2C56%2C46%2C45%2C65%2C44%2C55&startTime=2013-05-20T05%3A21%3A53%2B09%3A00

## TODO
* Link to more information about fields.
* Example
