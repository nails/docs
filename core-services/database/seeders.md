---
description: >-
  Generate development data automatically using database seeders, the Model
  seeder, and the seed helpers.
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

Rows are created using the model's `create()` method, so any behaviour the model applies on creation (slugs, tokens, locale, etc.) is respected. If the model is [localised](../../key-concepts/factory/models/), rows are created in the default locale. If `create()` fails, the seeder throws a `NailsException` containing the model's last error.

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
