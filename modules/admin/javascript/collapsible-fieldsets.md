---
description: Opt-in collapsible fieldset cards.
---

# Collapsible Fieldsets

A fieldset with `data-collapse` turns its legend into a disclosure button so the group can be folded away. This is opt-in; fieldsets without the attribute stay open.

```markup
<fieldset data-collapse>
    <legend>Associations</legend>
    <!-- open on load -->
</fieldset>

<fieldset data-collapse="closed">
    <legend>Related content</legend>
    <!-- closed on load -->
</fieldset>
```

| Attribute value | Initial state |
| --------------- | ------------- |
| (bare), `open`, `expanded`, `true`, `1` | Open |
| `closed`, `close`, `collapsed`, `false`, `0` | Closed |

The closed default is applied in CSS from the attribute so the body is hidden before JS runs.

On [DefaultController](../controllers/default-controller.md) edit screens, named fieldsets generated from `describeFields()` opt in through `CONFIG_EDIT_FIELDSET_COLLAPSE` rather than a property on each field:

```php
const CONFIG_EDIT_FIELDSET_COLLAPSE = ['SEO', 'Advanced'];

const CONFIG_EDIT_FIELDSET_COLLAPSE = [
    'SEO'      => 'open',
    'Advanced' => 'closed',
];

const CONFIG_EDIT_FIELDSET_COLLAPSE = [
    'Details' => ['Advanced' => 'closed'],
    'Meta'    => ['SEO' => 'open'],
];
```

A flat list makes those fieldsets collapsible and starts them open. A map sets the initial state. A map of tab label => that same shape disambiguates fieldsets that share a name across tabs. Unnamed fieldsets (no legend) cannot collapse; the plugin requires a legend.

## Errors

A fieldset that contains a validation error always starts open, whatever the attribute asks for.

## Limits

The legend’s contents are moved into a `<button>`. A fieldset is ignored (and a console warning is logged) when:

* it has no `<legend>`
* the legend already contains a control (`a`, `button`, `input`, `select`, `textarea`, `label`, …)

Opening a fieldset calls `refreshUi()` so plugins inside it can measure themselves.
