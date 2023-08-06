<!-- Name: Cache types -->
<!-- Version: 12 -->
<!-- Author: kmo -->
# Assignments: Cache Types


SimpleID stores various transient data in a cache.  Each item in the cache is assigned a *type* as well as a *key* unique to that type.

This page sets out the cache types that are available, and cache types which are reserved.

## `association`

|Property|Value|
|--------|-----|
|Key|Association handle|

Stores data in relation to the OpenID association with a relying party.  The association is identified by the association handle.

Contains the following keys and values:

|Key|Value|
|---|-----|
|`assoc_handle`|  The association handle|
| `assoc_type`|  The association type|
| `created`|  The time the association was created|
| `mac_key`|  The secret key|
| `private`|  The integer `1` if the association is a private associated (used for stateless verification), or omitted if otherwise|


## `autologin-`_user name_

|Property|Value|
|--------|-----|
|Key|Autologin token ID|

Stores data to enable automatic logins.  The computer-user combination is identified using the autologin token ID, which is also stored as a cookie on the user's computer.

The type is appended with the name of the user.

## `cert`

|Property|Value|
|--------|-----|
|Key|SSL client certificate string|
|Since|0.9|

Stores the SSL client certificate strings of the user with the specified user name.

## `client-dynamic`

|Property|Value|
|--------|-----|
|Key|Client ID|
|Since|0.9|

Stores data in relation to the dynamically registered clients under the OpenID Connect Client Registration Protocol.

## `identity`

|Property|Value|
|--------|-----|
|Key|User name|

Stores the identity URL of the user with the specified user name.

## `login`

See [`user`](#user).

## `op`

Reserved for testing.

## `op-list`

Reserved for testing.

## `request-nonce`

Reserved for testing.

## `response-nonce`

Reserved for testing.

## `rp`

|Property|Value|
|--------|-----|
|Key|User name|
|Deprecated|Migrated into the user store from version 0.7|

Stores user preferences related to individual relying parties.

## `rp-info`

|Property|Value|
|--------|-----|
|Key|Discovery URL for a realm|
|Since|0.8|

Stores data regarding services discovered for a specified realm.

## `rp-services`

|Property|Value|
|--------|-----|
|Key|Discovery URL for a realm|
|Since|0.7|
|Deprecated|Renamed to rp-info from version 0.8|

Stores data regarding services discovered for a specified realm.

## `session`

Reserved for future use.

## `stateless`

|Property|Value|
|--------|-----|
|Key|Value of openid.response_nonce|
|Since|0.8|

If an OpenID positive assertion is signed using a private association, the `openid.response_nonce` needs to be stored so that the relying party can only verify the assertion once.

## `test-suite-state`

Reserved for testing.

## `token`

|Property|Value|
|--------|-----|
|Key|Constant `SIMPLEID_BASE_URL`|
|Deprecated|Migrated as [Application settings: site-token](https://github.com/simpleid/simpleid/wiki/Application-settings#site-token) from version 0.7||

## `upgrade`

|Property|Value|
|--------|-----|
|Key|Randomly assigned|
|Since|0.7|

Stores information regarding upgrade functions to execute as part of the upgrade process.

## `user`

|Property|Value|
|--------|-----|
|Key|User name|

Stores the PHP session ID of the user with the specified name.  This item is created when the user successfully logs into SimpleID.  This means that users can only be logged in from one computer at a time.

## `user-nonce`

|Property|Value|
|--------|-----|
|Key|Nonce value|

Existence of a cache item with the specified nonce value flags that the nonce has been assigned to a login form.  This nonce is inserted into the login form to prevent automated repeated login attempts.
