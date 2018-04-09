<!-- Name: Application settings -->
<!-- Version: 2 -->
<!-- Author: kmo -->
# Assignments: Application Settings


From version 0.7, SimpleID introduced the concept of *_application settings*_.  Application settings are single pieces of data stored in the persistent data store.

Prior to version 0.7, these application settings are stored as part of the cache.

This page sets out the application settings that are available, and application settings which are reserved for future use.

## `site-pairwise-token`

|Property|Value|
|-----|---|
|Since|2.0|

`site-pairwise-token` stores a seed value used to create pairwise pseudonomyous identifiers (PPIDs) under OpenID connect.

This application setting is calculated once.


## `site-token`

|Property|Value|
|-----|---|
|Previously|[Cache type: token](https://github.com/simpleid/simpleid/wiki/Cache-types#token)|
|Since|0.7|

`site-token` stores a seed value used to create form tokens.  Form tokens are inserted into forms in order to prevent [cross site request forgery](http://en.wikipedia.org/wiki/Cross_site_request_forgery) attacks.

This application setting is calculated once.

## `version`

|Property|Value|
|-----|---|
|Previously|none|
|Since|0.7|

`version` stores the version of SimpleID present in the most recent run of `upgrade.php`.  This is not necessarily the version of SimpleID that is currently installed.

Running `upgrade.php` will update this application setting to the currently installed version.

If this application setting is missing, then it can be assumed that SimpleID 0.6 or earlier was the most recently installed version.