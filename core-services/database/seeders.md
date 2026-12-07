---
description: >-
  Generate development data automatically using database seeders, the Model
  seeder, the seed helpers, and the seeder traits.
---

# Seeders

Database seeding generates content for your database tables automatically. Seeders are useful for populating a fresh development database, building out views against realistic data, and creating fixtures that every developer on the team shares.

Seeders are discovered from the app and from every installed [component](../../key-concepts/components/), and are executed using the `db:seed` command.

## How seeders are discovered

Nails looks in the `Database\Seeder` namespace of each component for classes which:

* implement `Nails\Common\Interfaces\Database\Seeder`, and
* can be instantiated (i.e. are not abstract).

| Component         | Namespace                                |
| ----------------- | ---------------------------------------- |
| The app           | `App\Database\Seeder`                    |
| An installed module | `Nails\{Module}\Database\Seeder`       |

Seeders are executed in ascending order of `getPriority()`, then alphabetically by class name.

{% hint style="info" %}
Seeders are for development and testing. `db:seed` will refuse to run when the environment is `PRODUCTION`.
{% endhint %}

## Creating seeders

There are two ways to write a seeder:

1. Extend `Nails\Common\Console\Seed\Model` - the [Model seeder](seeders.md#the-model-seeder) analyses a model and generates rows of correctly typed data for you.
2. Implement `Nails\Common\Interfaces\Database\Seeder` yourself and write the logic by hand, see [Custom seeders](seeders.md#custom-seeders).

### Generating a Model seeder

Use the `make:db:seeder` command, passing the name of the model (as used with the [Factory](../../key-concepts/factory/)) and, optionally, the model's provider (defaults to `app`). Multiple models can be passed in at once, separated by commas:

```bash
nails make:db:seeder Book,BookReview,Movie
# Generates: App\Database\Seeder\Book
# Generates: App\Database\Seeder\BookReview
# Generates: App\Database\Seeder\Movie
```

The command checks the model can be loaded before creating the seeder, pass `--skip-check` to bypass this. If a seeder already exists at the target path, the command aborts and removes any seeders it created during that run.

{% hint style="info" %}
Creating a model with `make:model` also creates a seeder for it. Pass `--skip-seeder` to opt out.
{% endhint %}

Each generated seeder looks like this:

```php
namespace App\Database\Seeder;

use Nails\Common\Console\Seed\Model;

class Book extends Model
{
    const CONFIG_MODEL_NAME = 'Book';
}
```

{% hint style="warning" %}
The generated file always uses the model's name as the class name, so the model `BookReview` produces `App\Database\Seeder\BookReview`. You are free to move seeders into sub-namespaces after they have been created, just be sure to update the `namespace` declaration to match.
{% endhint %}

## The Model seeder

`Nails\Common\Console\Seed\Model` removes the boilerplate involved in seeding a model. It loads the model, inspects the fields the model describes (`describeFields()`), and creates a number of rows populated with data suited to each field's type.

{% hint style="info" %}
`Nails\Common\Console\Seed\DefaultSeed` and `Nails\Common\Console\Seed\Base` still exist but are deprecated. Extend `Model`, or implement the interface and use the trait directly.
{% endhint %}

### Configuration

At a minimum a seeder must define `CONFIG_MODEL_NAME`. If the model is provided by a component rather than the app, also set `CONFIG_MODEL_PROVIDER`:

```php
namespace App\Database\Seeder;

use Nails\Common\Console\Seed\Model;

class Author extends Model
{
    const CONFIG_MODEL_NAME     = 'Author';
    const CONFIG_MODEL_PROVIDER = 'app';
}
```

The full set of constants, and their defaults:

| Constant                | Default                                                                       | Description                                         |
| ----------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------- |
| `CONFIG_MODEL_NAME`     | `''`                                                                          | The model to seed (required)                        |
| `CONFIG_MODEL_PROVIDER` | `'app'`                                                                       | The model's provider                                |
| `CONFIG_NUM_PER_SEED`   | `20`                                                                          | The number of rows to create                        |
| `CONFIG_PRIORITY`       | `100`                                                                         | Execution order; lower numbers run first            |
| `CONFIG_IGNORE_FIELDS`  | `id`, `is_deleted`, `created`, `created_by`, `modified`, `modified_by`        | Fields which are never generated                    |

{% hint style="info" %}
Hand-written seeders using the trait have a priority of `0` unless they override `getPriority()`, so by default they run before Model seeders. This is usually what you want, as it allows them to create the rows which Model seeders depend on.
{% endhint %}

### How data is generated

For each row, `Model` calls `generate(array $fields)`, which asks `generateValue()` for a value for each field, based on the field's type:

| Field type                        | Generated value                       |
| --------------------------------- | ------------------------------------- |
| `textarea`                        | Lorem Ipsum paragraph                 |
| `wysiwyg`                         | Lorem Ipsum HTML                      |
| `number`, `timecode`              | Random integer (0 - 1000)             |
| `boolean`                         | Random boolean                        |
| `datetime`                        | Random datetime (`Y-m-d H:i:s`)       |
| `date`                            | Random date (`Y-m-d`)                 |
| `time`                            | Random time (`H:i:s`)                 |
| `dropdown`                        | A random one of the field's options   |
| `dropdown_multiple`               | A random selection of the options     |
| `url`                             | Random URL                            |
| Anything else                     | 3 - 6 Lorem Ipsum words               |

Values are truncated to the field's `max_length` where one is defined.

Once all fields have been generated, the seeder applies some model-aware adjustments:

* **Label** - if the model has a label column the value is title-cased.
* **Slugs** - if the model uses the `Slug` trait and slugs are set automatically, the generated slug is discarded so the model can create it.
* **Tokens** - likewise for the `Token` trait and automatic tokens.
* **Publishable** - if the model uses the `Publishable` trait, the expiry date is generated to fall after the published date.

Each row is written by `createRecord()`, which calls the model's `create()` method, so any behaviour the model applies on creation (slugs, tokens, locale, etc.) is respected. If the model is [localised](../../key-concepts/factory/models/), rows are created in the default locale. If `create()` fails, the seeder throws a `NailsException` containing the model's last error.

{% hint style="info" %}
A Model seeder creates `CONFIG_NUM_PER_SEED` rows every time it runs, so running `db:seed` twice doubles the data. Use the [FillsToCount](seeders.md#fillstocount) trait to create only the rows that are missing.
{% endhint %}

### Customising generated data

The generated data is correct from a type point of view but may not be valid for your application. For example, an integer column may actually be a foreign key. Override `generate()` to adjust the values:

```php
namespace App\Database\Seeder;

use Nails\Common\Console\Seed\Model;
use Nails\Common\Exception\NailsException;

class Book extends Model
{
    const CONFIG_MODEL_NAME = 'Book';

    protected function generate(array $aFields): array
    {
        $data = parent::generate($aFields);

        $data['author_id'] = $this->randomId('Author', 'app');
        if (empty($data['author_id'])) {
            throw new NailsException('All books must have an author.');
        }

        return $data;
    }
}
```

Here `randomId()` needs authors to exist already. Model seeders share a priority of `100` and are otherwise ordered alphabetically, so give seeders which others depend on a lower `CONFIG_PRIORITY`:

```php
class Author extends Model
{
    const CONFIG_MODEL_NAME = 'Author';
    const CONFIG_PRIORITY   = 50;
}
```

{% hint style="info" %}
The [seed helpers](seeders.md#seed-helpers) are available inside your seeder and are most useful here.
{% endhint %}

### Changing how records are written

`createRecord(Base $model, array $data): void` writes one generated row. Override it when a record is stored as more than one row, for example a parent row and one translation per language. The framework only passes the generated data, so the seeder decides how translations are stored:

```php
namespace App\Database\Seeder;

use Nails\Common\Console\Seed\Model;
use Nails\Common\Model\Base;
use Nails\Factory;

class Book extends Model
{
    const CONFIG_MODEL_NAME = 'Book';

    protected function createRecord(Base $model, array $data): void
    {
        $id       = $model->create(['isbn' => $data['isbn']]);
        $database = Factory::service('Database');

        foreach (['en', 'de'] as $language) {
            $database->insert(sprintf('%s_translation', $model->getTableName()), [
                'book_id'  => $id,
                'language' => $language,
                'label'    => $data['label'],
            ]);
        }
    }
}
```

The loop that calls `createRecord()` is `createRecords(Base $model, int $count): void`. `execute()` passes `CONFIG_NUM_PER_SEED`. The [FillsToCount](seeders.md#fillstocount) trait passes only the shortfall.

## Seeder traits

Four traits in `Nails\Common\Traits\Database\Seeder` add common behaviour to a Model seeder. They are opt-in: a seeder that does not use them behaves as described above.

| Trait                | Use it to                                                       | Needs                                  |
| -------------------- | --------------------------------------------------------------- | -------------------------------------- |
| `FillsToCount`       | Create only the rows needed to reach `CONFIG_NUM_PER_SEED`      | `Seed\Model`                           |
| `AssignsForeignKeys` | Point foreign key columns at rows which already exist           | The `Seeder` trait (any seeder)        |
| `LinksRecords`       | Fill a pivot (link) table                                       | `Seed\Model`                           |
| `GeneratesValues`    | Turn generated values into a row the model can save             | `Seed\Model` and `AssignsForeignKeys`  |

```php
namespace App\Database\Seeder;

use Nails\Common\Console\Seed\Model;
use Nails\Common\Traits\Database\Seeder\AssignsForeignKeys;
use Nails\Common\Traits\Database\Seeder\FillsToCount;
use Nails\Common\Traits\Database\Seeder\GeneratesValues;

class Book extends Model
{
    use AssignsForeignKeys;
    use FillsToCount;
    use GeneratesValues;

    const CONFIG_MODEL_NAME   = 'Book';
    const CONFIG_NUM_PER_SEED = 8;
    const CONFIG_PRIORITY     = 60;

    protected function foreignKeys(): array
    {
        return [
            'author_id' => 'Author',
        ];
    }

    protected function label(): string
    {
        return $this->nextItem(['Emma', 'Persuasion', 'Mansfield Park']);
    }

    protected function adjustRow(array $data): array
    {
        $data['isbn'] = sprintf('978%010d', $this->randomInteger(0, 9999999999));

        return $data;
    }
}
```

### FillsToCount

`execute()` counts the model's rows and creates only `CONFIG_NUM_PER_SEED` minus that number. When the table already holds enough rows, nothing is created, so `db:seed` can run again without duplicating data. Records are still written by `createRecord()`, so localised models are still created in the default locale.

An empty `CONFIG_MODEL_PROVIDER` is treated as `app`.

### AssignsForeignKeys

| Method                                          | Description                                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `foreignKeys(): array`                          | Override this. Model names keyed by column, e.g. `['author_id' => 'Author']`. Defaults to `[]`   |
| `modelProvider(string $model): string`          | The component which provides a model. Defaults to this seeder's `CONFIG_MODEL_PROVIDER` (`app` when empty) |
| `applyForeignKeys(array $row): array`           | Sets each column to `randomId()` of its model                                                     |

If a parent table is empty, `applyForeignKeys()` throws a `RuntimeException` (for example, `App\Database\Seeder\Book needs a Author row before it can seed author_id`) rather than writing a key which points at nothing. Give parent seeders a lower `CONFIG_PRIORITY` so they run first.

When a parent model comes from a module, return that module's slug from `modelProvider()`:

```php
use Nails\Auth;

protected function modelProvider(string $model): string
{
    return $model === 'User' ? Auth\Constants::MODULE_SLUG : 'app';
}
```

### LinksRecords

Fills a pivot table until it holds `CONFIG_NUM_PER_SEED` rows. Each row has the columns from `foreignKeys()` plus `created` and `modified`:

```php
namespace App\Database\Seeder;

use Nails\Common\Console\Seed\Model;
use Nails\Common\Traits\Database\Seeder\LinksRecords;

class BookGenre extends Model
{
    use LinksRecords;

    const CONFIG_MODEL_NAME   = 'BookGenre';
    const CONFIG_NUM_PER_SEED = 12;
    const CONFIG_PRIORITY     = 100;

    protected function foreignKeys(): array
    {
        return [
            'book_id'  => 'Book',
            'genre_id' => 'Genre',
        ];
    }
}
```

Rows are inserted with the `Database` service rather than `Model::create()`, because the formatters for related records can expect columns which are not loaded while seeding. `LinksRecords` already includes `FillsToCount` and `AssignsForeignKeys`, so a pivot seeder imports `LinksRecords` alone, and `foreignKeys()`, `modelProvider()` and `applyForeignKeys()` are available. A seeder which still imports `AssignsForeignKeys` as well keeps working. Do not combine it with `GeneratesValues`: both define `generate()`.

To customise the keys, override `applyForeignKeys()` and call the trait's version through an alias on `LinksRecords`:

```php
class BookGenre extends Model
{
    use LinksRecords {
        applyForeignKeys as assignForeignKeys;
    }

    const CONFIG_MODEL_NAME   = 'BookGenre';
    const CONFIG_NUM_PER_SEED = 12;

    protected function foreignKeys(): array
    {
        return [
            'book_id'  => 'Book',
            'genre_id' => 'Genre',
        ];
    }

    protected function applyForeignKeys(array $row): array
    {
        $row             = $this->assignForeignKeys($row);
        $row['position'] = $this->randomInteger(1, 5);

        return $row;
    }
}
```

{% hint style="warning" %}
Put the alias on `LinksRecords`. If a seeder imports both traits and aliases `applyForeignKeys` on `AssignsForeignKeys`, PHP fails with "An alias was defined for method applyForeignKeys(), which exists in both", because the method now arrives from both traits. Importing `LinksRecords` alone avoids this, and there is no need for `insteadof`.
{% endhint %}

### GeneratesValues

`generate()` takes the Model seeder's values and then, in order:

1. sets columns ending `_id` (unless listed in `foreignKeys()`), `_ids`, `_hash` and `_by` to `null`,
2. calls `applyForeignKeys()`,
3. sets the label from `label()` when it is not empty; JSON columns from `jsonValue()`; date and datetime columns to the past, or to the future when `isFutureDateKey()` matches; `email`, `email_address`, `*_email` and `*_email_address` columns to `email()`; `telephone`, `phone`, `mobile`, `*_telephone` and `*_phone` columns to `telephone()`; `excerpt` to a sentence; and `is_published` to `true`,
4. passes the row to `adjustRow()`.

Override these methods to supply your own values:

| Method                                             | Default                                                      |
| -------------------------------------------------- | ------------------------------------------------------------ |
| `label(): string`                                  | `''`, which keeps the generated label                        |
| `nextItem(array $items): string`                   | A helper for `label()`: returns the items in order, wrapping round, so N rows get N distinct values |
| `adjustRow(array $data): array`                    | Returns `$data` unchanged                                    |
| `telephone(): string`                              | Ten random digits                                            |
| `jsonValue(string $key): ?string`                  | `null`, which leaves the column empty                        |
| `isFutureDateKey(string $key): bool`               | `true` when the column name contains `expire`, `end`, `deadline` or `renew` |
| `clearUnusedColumns(array $data): array`           | Step 1 above                                                 |
| `normaliseValues(array $data, array $fields): array` | Step 3 above                                               |

To write a parent row and its translations, combine `FillsToCount` and `GeneratesValues` and override `createRecord()`, as shown in [Changing how records are written](seeders.md#changing-how-records-are-written).

### Moving from your own copies

If your app already has its own `FillsToCount`, `AssignsForeignKeys`, `LinksRecords` or `GeneratesValues` traits with these names and hooks:

1. Delete your copies.
2. In each seeder, change the imports to `Nails\Common\Traits\Database\Seeder\…`. The trait names, hook names and signatures are unchanged.
3. If one of your own traits has its own `execute()` that counts and then creates the shortfall, delete that `execute()`. Use `FillsToCount` in the trait, and move the code that writes a record into `createRecord(Base $model, array $data): void`. Any setup that must happen before counting, such as defining a constant that changes how the model counts, goes in `pre()`, which `db:seed` calls before `execute()`.
4. Run `db:seed` twice and check that the second run creates nothing.

## Custom seeders

A seeder is any class in a `Database\Seeder` namespace which implements `Nails\Common\Interfaces\Database\Seeder`. The interface defines:

| Method                                  | Description                                                                 |
| --------------------------------------- | --------------------------------------------------------------------------- |
| `__construct(PDODatabase $oDb)`         | Receives the database connection                                            |
| `static getPriority(): int`             | Execution order; lower numbers run first                                    |
| `pre(): self`                           | Called before `execute()`, for setup                                        |
| `execute(): self`                       | The main seeding logic                                                      |
| `post(): self`                          | Called after `execute()`, for clean up                                      |

Each seeder is run as `pre()` → `execute()` → `post()`. Every method returns `$this`.

### The Seeder trait

`Nails\Common\Traits\Database\Seeder` implements everything in the interface except `execute()`, so you only need to write the seeding logic. It:

* stores the database connection in the protected property `$oDb`,
* provides a default priority of `0`, and empty `pre()` and `post()` methods,
* includes all of the [seed helpers](seeders.md#seed-helpers).

### Defined entities

Use a custom seeder when you want specific, known rows rather than random ones, for example a fixed set of categories or an administrator account:

```php
namespace App\Database\Seeder;

use Nails\Common\Exception\NailsException;
use Nails\Common\Interfaces;
use Nails\Common\Traits;
use Nails\Factory;

class Genre implements Interfaces\Database\Seeder
{
    use Traits\Database\Seeder;

    const GENRES = ['Fiction', 'Non-fiction', 'Poetry', 'Biography'];

    public function execute(): self
    {
        $model = Factory::model('Genre', 'app');

        foreach (self::GENRES as $label) {
            if (!$model->create(['label' => $label])) {
                throw new NailsException('Failed to create genre. ' . $model->lastError());
            }
        }

        return $this;
    }
}
```

You can also combine the two approaches: define the entities you need, then loop and use the helpers to create supporting data around them.

Override `getPriority()` to control ordering relative to other seeders:

```php
public static function getPriority(): int
{
    return 10;
}
```

## Seed helpers

The `Seeder` trait composes several smaller traits (under `Nails\Common\Traits\Database\Seeder`) which provide `protected` helper methods. They are available in any class which uses the `Seeder` trait, including all Model seeders.

### Scalar

| Method                                   | Description                                      |
| ---------------------------------------- | ------------------------------------------------ |
| `randomBool(): bool`                     | Randomly `true` or `false`                       |
| `randomInteger($low = 0, $high = 1000)`  | A random integer between the bounds (inclusive)  |

### Collection

| Method                                                  | Description                                                                                                          |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `randomItem(array $items)`                              | A random value from the array                                                                                        |
| `randomItems(array $items, $num = null, $allowEmpty = true)` | A random selection of values (re-indexed). When `$num` is `null` a random number is chosen; `$allowEmpty = false` guarantees at least one |

### Strings

| Method                                    | Description                                                         |
| ----------------------------------------- | ------------------------------------------------------------------- |
| `email($domain = 'example.com'): string`  | A random email address, e.g. `lorem-ipsum-dolor@example.com`        |
| `url($protocol = 'https', $tld = '.com')` | A random URL, e.g. `https://lorem-ipsum.com`                        |

### Lorem Ipsum

| Method                                              | Description                                                         |
| --------------------------------------------------- | ------------------------------------------------------------------- |
| `loremWord($numWords = 5)`                          | A space separated string of random words                            |
| `loremSentence($numSentences = 1)`                  | One or more sentences                                               |
| `loremParagraph($numParagraphs = 1, $first = '')`   | Paragraphs separated by blank lines; `$first` sets the first paragraph's text |
| `loremHtml($numParagraphs = 3, $first = '')`        | As `loremParagraph()`, with each paragraph wrapped in `<p>` tags    |

### Dates and times

Bounds are anything accepted by PHP's `strtotime()`. When omitted, the range defaults to one year in the past through one year in the future.

| Method                                             | Description                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------- |
| `randomDateTime($low = null, $high = null, $format = 'Y-m-d H:i:s')` | A random datetime between the bounds          |
| `randomFutureDateTime($high = null)`               | A random datetime between now and `$high`                        |
| `randomPastDateTime($low = null)`                  | A random datetime between `$low` and now                         |
| `randomDate($low = null, $high = null, $format = 'Y-m-d')`           | A random date between the bounds              |
| `randomFutureDate($high = null)`                   | A random date between today and `$high`                          |
| `randomPastDate($low = null)`                      | A random date between `$low` and today                           |
| `randomTime($lowHour = 0, $highHour = 23, $lowMin = 0, $highMin = 59, $padHour = true, $padMin = true, $pad = '0')` | A random `HH:MM` time string |

### Model

| Method                                                              | Description                                                                                          |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `randomId(string $model, string $provider, array $data = []): ?int` | The ID of a random row from the model, or `null` if the table is empty. `$data` is passed to `getRandom()`, so you can restrict the pool |

```php
$data['author_id'] = $this->randomId('Author', 'app');

// Only pick from published authors
$data['author_id'] = $this->randomId('Author', 'app', ['where' => [['is_published', true]]]);
```

## Running seeders

Execute all available seeders using the `db:seed` command:

```bash
nails db:seed
```

The command will list the seeders it is about to run, in order, and ask for confirmation before continuing. It aborts if the environment is `PRODUCTION`.

To rebuild the database before seeding, use the `--fresh` flag (this runs `db:rebuild` first):

```bash
nails db:seed --fresh
```

To see which seeders are available without running them, use `--list`:

```bash
nails db:seed --list

The following seeders are available:

 - [app] Author
 - [app] Book
 - [app] Genre
 - [vendor/module] Some\Seeder
```

### Filtering

`db:seed` accepts two optional arguments for filtering: the component, and a comma-separated list of class names. Class names are relative to the component's `Database\Seeder` namespace.

```bash
# Only seeders provided by the app
nails db:seed app --list

# Only specific seeders provided by the app
nails db:seed app Book,Book\\Review
```

{% hint style="warning" %}
Note the double slash in the above command, this is because backslash is an escape character so for the literal slash to be parsed by the command, it needs to be escaped.
{% endhint %}

If no seeders match, the command tells you and exits successfully. If you have not yet written any, create one with `make:db:seeder`.
