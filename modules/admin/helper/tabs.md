---
description: An overview of how to use Admin's tab helper to generate tabbed content.
---

# Tabs

Generate tabs using the `tabs()` static method on the `\Nails\Admin\Helper` class. The helper emits the markup the [Tabs plugin](../javascript/tabs.md) binds to.

## Defining Tabs

The `tabs()` method accepts an array of tab definitions as its first argument. Each definition contains two properties: `label` and `content`.

The `label` property is what will appear in the tab itself, whereas the `content` property is the contents which is revealed when the tab is clicked.

```php
echo \Nails\Admin\Helper::tabs([
    [
        'label'   => 'Tab Number 1',
        'content' => 'The contents of tab 1',
    ],
    [
        'label'   => 'Tab Number 2',
        'content' => 'The contents of tab 2',
    ],
]);
```

{% hint style="info" %}
The `content` element can also be a `\Closure` with the closure's return value being what is rendered.
{% endhint %}

## Fieldset wrap

If a tab’s content does not already contain a `<fieldset>`, the helper wraps it in one (with no legend). That gives DefaultController tab pages the same card chrome as a fieldset you wrote yourself. Content that already includes a fieldset is left alone. Put `data-no-fieldset` on the content to opt out of the wrap.

## Grouped fields

[DefaultController](../controllers/default-controller.md) and [Settings pages](../settings-pages.md) build tabs from model/setting fields with `Helper::tabsFromGroupedFields()`. Pass `[tabLabel => [fieldsetLabel => Field[]]]` (a tab or fieldset value may also be a string or `\Closure`). Named fieldsets become `<fieldset><legend>` cards inside the tab; a tab that only has unnamed fields is left for the wrap above.

```php
echo \Nails\Admin\Helper::tabsFromGroupedFields(
    $tabs,
    $item,
    $collapseConfig // CONFIG_EDIT_FIELDSET_COLLAPSE
);
```

## Tab Groups

If multiple tabs appear on a page they can be grouped using the second argument of the `tabs` method. Tabs which share a group are controlled together, i.e. clicking `Tab Number 2` in any group will activate that tab in all groups.

By default, all tab groups work independently.

For a pill switcher under a heavier workspace row, add `tabs--segmented` on the `<ul>` yourself — `Helper::tabs()` emits the default card style. See [Tabs (JS)](../javascript/tabs.md#segmented-tabs).

## Tabs and POST

Each tab group contains a hidden input element which stores the current tab. This is pre-populated using `POST` data and defines which tab to default to. This allows the tab group to open at the same tab it was on when the containing form was submitted. The primary use case here is submitting a form and the page reopening having failed validation, we'd like the user to stay on the same tab to avoid confusion.

## Tabs and errors

By default the tab which is revealed by default is the first in the list. However, if any of the tabs contain validation errors (i.e. elements with the `.error` class) then the tab button will highlight this and the user will be taken to the first tab containing an error.
