---
description: Report where CDN objects are used, find unused objects, and replace or remove references.
---

# Monitor

CDN objects are referenced in many ways — foreign-key columns, comma-separated IDs, URLs embedded in HTML or text, widget JSON, or metadata — so usage cannot be tracked by database constraints alone. The monitor asks each mapper where to look, then lists the locations and can remove or replace references.

Admin shows two screens under Utilities, for users with the matching permission:

* **CDN: Find Usages** (`Nails\Cdn\Admin\Permission\Object\Usages`) — locate every usage of a given object, with actions to view the referencing record, remove references, replace the object with another, or delete the object.
* **CDN: Unused Objects** (`Nails\Cdn\Admin\Permission\Object\Unused`) — list objects flagged as unused by the background scan.

## Mappers

A mapper is any instantiable class under a component's `Cdn\Monitor` namespace that implements `Nails\Cdn\Interfaces\Monitor`.

The app namespace is `App\Cdn\Monitor`. Framework modules ship mappers for their own data (for example, `module-auth` monitors user profile images and import CSVs, `module-cms` monitors pages, blocks, and widget data, and `module-admin` monitors export downloads).

Each mapper implements:

* `getLabel(): string` — a human-readable identifier for the monitor.
* `locate(CdnObject $oObject): array` — returns an array of `Nails\Cdn\Factory\Monitor\Detail` instances describing where the object is used.
* `delete(Detail $oDetail, CdnObject $oObject): void` — removes the reference described by `$oDetail` (does not delete the CDN object itself).
* `replace(Detail $oDetail, CdnObject $oObject, CdnObject $oReplacement): void` — replaces the reference with `$oReplacement`.

Each `Detail` holds the mapper, an optional data object (shown in the CLI and passed back to `delete()` / `replace()`), and an array of `Nails\Cdn\Factory\Monitor\Detail\Action` links rendered in the admin UI.

### Base classes

`module-cdn` ships four abstract base classes under `Nails\Cdn\Cdn\Monitor` for common storage patterns:

#### `ObjectIsInColumn`

Matches a single integer object ID column on a model. Includes soft-deleted records when the model is non-destructive. `delete()` sets the column to `null`; `replace()` updates it to the replacement object's ID.

```php
namespace App\Cdn\Monitor\Book;

use Nails\Cdn\Cdn\Monitor\ObjectIsInColumn;
use Nails\Common\Model\Base;
use Nails\Factory;

class CoverImage extends ObjectIsInColumn
{
    public function getLabel(): string
    {
        return 'Book: Cover Image';
    }

    public function getModel(): Base
    {
        return Factory::model('Book', 'app');
    }

    protected function getColumn(): string
    {
        return 'cover_image_id';
    }
}
```

Override `getQuerySelect()`, `getQueryConditions()`, `getQuerySort()`, `getEntityLabel()`, or `generateActions()` to customise the query, label, or admin action links.

#### `ObjectIsCsvInColumn`

Extends `ObjectIsInColumn` for columns storing a comma-separated list of object IDs. `locate()` returns one `Detail` per matching ID; `delete()` removes the ID from the list; `replace()` swaps it in place.

#### `ObjectIsUrlInText`

Extends `ObjectIsInColumn` for text or HTML columns containing object URLs (matched via `LIKE` against `{bucket-slug}/{disk-filename}`). `replace()` performs a string replacement of that path. `delete()` throws a `CdnException` because stripping a URL from arbitrary text can break markup.

#### `ObjectHasMetaDataKey`

Matches objects that carry a specific metadata key (implement `getLabel()` and `getKey()`). Useful for protecting system-managed objects from being flagged as unused. Both `delete()` and `replace()` throw a `CdnException`.

Implement `Nails\Cdn\Interfaces\Monitor` directly when the lookup does not fit these patterns.

## Console and cron

Two console commands expose the monitor service:

* `cdn:monitor:usages <object_id>` — prints a table of all usages for the object and prompts to delete references, replace them with another object ID, or exit.
* `cdn:monitor:unused` — scans all CDN objects and tags unused ones with system metadata. Supports `--force` (`-f`) to run even if a scan is marked as running, and `--reset` (`-r`) to clear the running flag without scanning.

The `Nails\Cdn\Cron\Task\Monitor\Unused` cron task runs `cdn:monitor:unused --force` daily at `01:30`.

When an object has no usages, the scan sets two system metadata keys on it:

* `cdn:monitor:unused` (`1`)
* `cdn:monitor:unused:since` (ISO-8601 timestamp of when it was first seen unused)

Both keys are removed automatically on a subsequent scan if usages are found.

## System metadata keys

Classes under a component's `Cdn\MetaData\SystemKey` namespace that implement `Nails\Cdn\Interfaces\MetaData\SystemKey` are discovered by `Nails\Cdn\Service\Monitor::getSystemMetadataKeys()`. System keys are treated as read-only in the UI.
