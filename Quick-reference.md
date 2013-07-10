# Endpoints

## Assets

Method |Endpoint | Description
-------|----------|------------
[upload](data_api_assets_upload) | POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/assets/upload | Upload a file.

## Authentication

Method |Endpoint | Description
-------|----------|------------
[token](data_api_authentication_token) | POST https://your-host/your-mt-api.cgi/v1/token | Create new access token related to current session.
[revokeToken](data_api_authentication_revoketoken) | DELETE https://your-host/your-mt-api.cgi/v1/token | Invalidate current access token. This is not logout.
[revokeAuthentication](data_api_authentication_revokeauthentication) | DELETE https://your-host/your-mt-api.cgi/v1/authentication | Invalidate current session. This is like logout.
[authorization](data_api_authentication_authorization)|GET https://your-host/your-mt-api.cgi/v1/authorization|Return authorization(login) form as HTML.
[authentication](data_api_authentication_authentication)|POST https://your-host/your-mt-api.cgi/v1/authentication|Create new session and access token. This is like login.

## Blogs

Method |Endpoint | Description
-------|----------|------------
[listByUser](data_api_blogs_listbyuser)|GET https://your-host/your-mt-api.cgi/v1/users/{user_id}/sites|Retrieve a list of blogs by user.
[get](data_api_blogs_get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}|Retrieve a single blog by its ID.

## Categories

Method |Endpoint | Description
-------|----------|------------
[list](data_api_categories_list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/categories|Retrieve a list of categories.

## Comments

Method |Endpoint | Description
-------|----------|------------
[update](data_api_comments_update)|PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}|Update a comment.
[reply](data_api_comments_reply)|POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}|Reply to specified comment.
[listByEntries](data_api_comments_listbyentries)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/comments|Retrieve a list of categories for an entry.
[list](data_api_comments_list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments|Retrieve a list of comments.
[insert](data_api_comments_insert)|POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/comments|Create a new comment on an entry.
[get](data_api_comments_get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}|Retrieve a single comment by its ID.
[delete](data_api_comments_delete)|DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}
|Delete a comment.

## Entries

Method |Endpoint | Description
-------|----------|------------
[update](data_api_entries_update)|PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}|Update an entry.
[list](data_api_entries_list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries|Retrieve a list of entries.
[insert](data_api_entries_insert)|POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entrie|Create a new entry.
[get](data_api_entries_get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}|Retrieve a single entry by its ID.
[delete](data_api_entries_delete)|DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}|Delete an entry.

## Publish

Method |Endpoint | Description
-------|----------|------------
[entries](data_api_publish_entries)|GET https://your-host/your-mt-api.cgi/v1/publish/entries|Rebuild the static archives in relation to specified entries.

## Statistics

Method |Endpoint | Description
-------|----------|------------
[visitsForPath](data_api_statistics_visitsforpath)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/path/visits|Retrieve visits count for each path from provider (e.g. Google Analytics).
[visitsForDate](data_api_statistics_visitsfordate)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/date/visits|Retrieve visits count for each date from provider (e.g. Google Analytics).
[pageviewsForPath](data_api_statistics_pageviewsforpath)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/path/pageviews|Retrieve pageviews count for each path from provider (e.g. Google Analytics).
[pageviewsForDate](data_api_statistics_pageviewsfordate)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/date/pageviews|Retrieve pageviews count for each date from provider (e.g. Google Analytics).

## Trackbacks

Method |Endpoint | Description
-------|----------|------------
[update](data_api_trackbacks_update)|PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}|Update a trackbacks.
[listByEntries](data_api_trackbacks_listbyentries)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/trackbacks|Retrieve a list of trackbacks for an entry.
[list](data_api_trackbacks_list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks|Retrieve a list of trackbacks.
[get](data_api_trackbacks_get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}|Retrieve a single trackback by its ID.
[delete](data_api_trackbacks_delete)|DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}|Delete a trackbacks.

## Users

Method |Endpoint | Description
-------|----------|------------
[update](data_api_users_update)|PUT https://your-host/your-mt-api.cgi/v1/users/{user_id}|Update user data.
[get](data_api_users_get)|GET https://your-host/your-mt-api.cgi/v1/users/{user_id}|Retrieve a single user by its ID.

## System

Method |Endpoint | Description
-------|----------|------------
[listEndpoints](data_api_system_listendpoints)|GET https://your-host/your-mt-api.cgi/v1/endpoints|Retrieve a list of endpoints.

## Permissions

Method |Endpoint | Description
-------|----------|------------
[list](data_api_permissions_list)|GET https://your-host/your-mt-api.cgi/v1/users/{user_id}/permissions|Retrieve a list of permissions for a user.

# Resources

Resource | Description
---------| -----------
[Assets](data_api_resource_assets) | Resource object for Asset.
[Blogs](data_api_resource_blogs) | Resource object for Blog.
[Categories](data_api_resource_categories) | Resource object for Category
[Comments](data_api_resource_comments) | Resource object for Comment
[Endpoints](data_api_resource_endpoints) | This is not made by MT Object. Resource object for endpoint information.
[Entries](data_api_resource_entries) | Resource object for Entry
[Permissions](data_api_resource_permissions) | This is not made by MT Object. Resource object for permission information.
[Statistics items for date](data_api_resource_statisticsdate) | This is not made by MT Object. Resource object for Statistics data.
[Statistics items for path](data_api_resource_statisticspath) | This is not made by MT Object. Resource object for Statistics data.
[Trackbacks](data_api_resource_trackbacks) | Resource object for Trackback.
[Users](data_api_resource_users) | Resource object for Author.
 