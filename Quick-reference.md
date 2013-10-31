# Endpoints

## Assets

Method |Endpoint | Description
-------|----------|------------
[upload](data-api-assets-upload) | POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/assets/upload | Upload a file.

## Authentication

Method |Endpoint | Description
-------|----------|------------
[token](data-api-authentication-token) | POST https://your-host/your-mt-api.cgi/v1/token | Create new access token related to current session.
[revokeToken](data-api-authentication-revoketoken) | DELETE https://your-host/your-mt-api.cgi/v1/token | Invalidate current access token. This is not logout.
[revokeAuthentication](data-api-authentication-revokeauthentication) | DELETE https://your-host/your-mt-api.cgi/v1/authentication | Invalidate current session. This is like logout.
[authorization](data-api-authentication-authorization)|GET https://your-host/your-mt-api.cgi/v1/authorization|Return authorization(login) form as HTML.
[authentication](data-api-authentication-authentication)|POST https://your-host/your-mt-api.cgi/v1/authentication|Create new session and access token. This is like login.

## Blogs

Method |Endpoint | Description
-------|----------|------------
[listByUser](data-api-blogs-listbyuser)|GET https://your-host/your-mt-api.cgi/v1/users/{user_id}/sites|Retrieve a list of blogs by user.
[get](data-api-blogs-get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}|Retrieve a single blog by its ID.

## Categories

Method |Endpoint | Description
-------|----------|------------
[list](data-api-categories-list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/categories|Retrieve a list of categories.

## Comments

Method |Endpoint | Description
-------|----------|------------
[update](data-api-comments-update)|PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}|Update a comment.
[reply](data-api-comments-reply)|POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}/replies|Reply to specified comment.
[listByEntries](data-api-comments-listbyentries)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/comments|Retrieve a list of categories for an entry.
[list](data-api-comments-list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments|Retrieve a list of comments.
[insert](data-api-comments-insert)|POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/comments|Create a new comment on an entry.
[get](data-api-comments-get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}|Retrieve a single comment by its ID.
[delete](data-api-comments-delete)|DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/comments/{comment_id}|Delete a comment.

## Entries

Method |Endpoint | Description
-------|----------|------------
[update](data-api-entries-update)|PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}|Update an entry.
[list](data-api-entries-list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries|Retrieve a list of entries.
[insert](data-api-entries-insert)|POST https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries|Create a new entry.
[get](data-api-entries-get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}|Retrieve a single entry by its ID.
[delete](data-api-entries-delete)|DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}|Delete an entry.

## Publish

Method |Endpoint | Description
-------|----------|------------
[entries](data-api-publish-entries)|GET https://your-host/your-mt-api.cgi/v1/publish/entries|Rebuild the static archives in relation to specified entries.

## Statistics

Method |Endpoint | Description
-------|----------|------------
[visitsForPath](data-api-statistics-visitsforpath)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/path/visits|Retrieve visits count for each path from provider (e.g. Google Analytics).
[visitsForDate](data-api-statistics-visitsfordate)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/date/visits|Retrieve visits count for each date from provider (e.g. Google Analytics).
[pageviewsForPath](data-api-statistics-pageviewsforpath)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/path/pageviews|Retrieve pageviews count for each path from provider (e.g. Google Analytics).
[pageviewsForDate](data-api-statistics-pageviewsfordate)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/date/pageviews|Retrieve pageviews count for each date from provider (e.g. Google Analytics).
[getProvider](data-api-statistics-getprovider)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/stats/provider|Retrieve a current effective provider.

## Trackbacks

Method |Endpoint | Description
-------|----------|------------
[update](data-api-trackbacks-update)|PUT https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}|Update a trackbacks.
[listByEntries](data-api-trackbacks-listbyentries)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/entries/{entry_id}/trackbacks|Retrieve a list of trackbacks for an entry.
[list](data-api-trackbacks-list)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks|Retrieve a list of trackbacks.
[get](data-api-trackbacks-get)|GET https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}|Retrieve a single trackback by its ID.
[delete](data-api-trackbacks-delete)|DELETE https://your-host/your-mt-api.cgi/v1/sites/{blog_id}/trackbacks/{trackback_id}|Delete a trackbacks.

## Users

Method |Endpoint | Description
-------|----------|------------
[update](data-api-users-update)|PUT https://your-host/your-mt-api.cgi/v1/users/{user_id}|Update user data.
[get](data-api-users-get)|GET https://your-host/your-mt-api.cgi/v1/users/{user_id}|Retrieve a single user by its ID.

## System

Method |Endpoint | Description
-------|----------|------------
[listEndpoints](data-api-system-listendpoints)|GET https://your-host/your-mt-api.cgi/v1/endpoints|Retrieve a list of endpoints.

## Permissions

Method |Endpoint | Description
-------|----------|------------
[list](data-api-permissions-list)|GET https://your-host/your-mt-api.cgi/v1/users/{user_id}/permissions|Retrieve a list of permissions for a user.

# Resources

Resource | Description
---------| -----------
[Assets](data-api-resource-assets) | Resource object for Asset.
[Blogs](data-api-resource-blogs) | Resource object for Blog.
[Categories](data-api-resource-categories) | Resource object for Category
[Comments](data-api-resource-comments) | Resource object for Comment
[Endpoints](data-api-resource-endpoints) | This is not made by MT Object. Resource object for endpoint information.
[Entries](data-api-resource-entries) | Resource object for Entry
[Permissions](data-api-resource-permissions) | This is not made by MT Object. Resource object for permission information.
[Statistics items for date](data-api-resource-statisticsdate) | This is not made by MT Object. Resource object for Statistics data.
[Statistics items for path](data-api-resource-statisticspath) | This is not made by MT Object. Resource object for Statistics data.
[Trackbacks](data-api-resource-trackbacks) | Resource object for Trackback.
[Users](data-api-resource-users) | Resource object for Author.
 