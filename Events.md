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
