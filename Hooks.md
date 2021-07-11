<!-- Name: Hooks -->
<!-- Version: 5 -->
<!-- Author: kelvinmo -->
# Hooks (SimpleID 1)

## What are hooks?

SimpleID uses "hooks" to interact with [[extensions]].

A hook is a PHP function which follows particular conventions.  These are:

 * The name of a function is always in the form of `extension_hook()`, where `extension` is the name of the extension (thus with the file name `extension.extension.php`) and `hook` is the name of the hook.
 * Each hook has a defined set of parameters and a specified result type.

## How do I use hooks?

Thus to extend SimpleID, an extension has to implement one or more hooks.  When required, SimpleID determines which extensions implement a hook and call that hook in all enabled extensions that implement it.

## Where can I get a list of hooks?

A list of hooks available can be found in [/extensions/hooks.php](https://github.com/simpleid/simpleid/blob/simpleid1/extensions/hooks.php).  This page lists all the hooks for a generic extension with the name `hook`.  For example, `hook_checkid` describes the `checkid` hook, which can be implemented by an extension with the name `example` using the `example_checkid` function.

# Events (SimpleID 2)

Hooks are migrated to PSR-14 events.  The following table sets out the old hooks documented in the `api` directory, and their replacement events

## IndexHooks

|Hook Name|Event class               |Event name (if different)|
|---------|--------------------------|-------------------------|
|`index`  |`SimpleID\Base\IndexEvent`|                         |

## ModuleHooks

|Hook Name    |Event class                                   |Event name (if different)|
|-------------|----------------------------------------------|-------------------------|
|`init`       |`SimpleID\Util\Events\BaseDataCollectionEvent`|`post_init`              |
|`upgradeList`|`SimpleID\Util\Events\BaseDataCollectionEvent`|`upgrade_list`           |
