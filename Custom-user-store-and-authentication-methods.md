<!-- Name: Custom user store and authentication methods -->
<!-- Version: 5 -->
<!-- Author: kelvinmo -->
# Custom user store and authentication methods (SimpleID 1)

## Introduction

In general, there are three different sets of data which SimpleID needs to store:

 * transient data (e.g. OpenID associations, sessions, auto-login)
 * application data (e.g. salt for form tokens)
 * user data (e.g. user names, passwords and settings)

By default, the functions used to read and write user data is contained in [www/filesystem.store.php](https://github.com/simpleid/simpleid/blob/simpleid1/www/filesystem.store.php).  Associated with these functions are functions related to checking a user's credentials (e.g. a user name and password combination) against the user data.

`filesystem.store.php` uses two separate files to store user data. One is the [identity file](http://simpleid.koinic.net/docs/1/identity-files), which is created by the user.  The other is the user store file, which is created by SimpleID.

Instead of using the file system, there are other methods to store user data, e.g. LDAP or an SQL database.  In addition, there are also additional methods for checking user credentials (e.g. using a physical token or SSL certificate).

In SimpleID versions up to 0.8, the logic for the user store and authentication method is combined into a single file - a customised version of `filesystem.store.php`.  In version 0.9, the two functions are separated, with the user store remaining in `*.store.php`, and user authentication implemented as an [[extension|Extensions]].

## How to create a custom user store

To implement a custom user store, make a copy of `filesystem.store.php`.  Make sure the file name ends with `.store.php`, e.g. `mysql.store.php`.

Open the new `.store.php` file in a text editor.  You will need to edit the functions in this file to place code to implement your custom user store.  At a high level, the functions you will need to edit are as follows:

|*Functionality*|*Functions to edit*|
|------|-----|
|Storing and retrieving user data (including user names and identity URLs)|`store_user_exists()`, `store_user_load()`, `store_user_updated_time()`, `store_get_uid()`, `store_get_uid_from_cert()`, `store_user_save()`, `_store_is_valid_name()`|
|Storing application settings|`store_get()`, `store_set()`, `store_del()`|


Details can be found in the [source code for filesystem.store.php](https://github.com/simpleid/simpleid/blob/simpleid1/www/filesystem.store.php).

## How to install a custom user store

The user store is loaded via the `SIMPLEID_STORE` configuration option in `config.php`.  Change this option from `filesystem` to the name of the custom `.store.php` file.  For example, if your file is called `mysql.store.php`, the configuration option will read


```php
    <?php define('SIMPLEID_STORE', 'mysql'); ?>
```

## How to create a custom authentication method

From SimpleID version 0.9, a custom authentication method is implemented as an [[Extensions|extension]].  The [[Hooks|hook]] `hook_user_verify_credentials` is used to determine whether the credentials supplied in the login form can be verified using the authentication method and, if so, whether they are correct.  Details on this hook can be found in the [hooks.php](https://github.com/simpleid/simpleid/blob/simpleid1/extensions/hooks.php).

See [www/extensions/certauth/certauth.extension.php](https://github.com/simpleid/simpleid/blob/simpleid1/www/extensions/certauth/certauth.extension.php) for an example.

## How to install a custom authentication method

You can install a custom authentication method just like any other extension.  See [the main SimpleID documentation](http://simpleid.koinic.net/docs/1/extensions/#installing) for instructions.