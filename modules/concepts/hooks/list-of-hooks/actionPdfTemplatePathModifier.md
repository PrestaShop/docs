---
Title: actionPdfTemplatePathModifier
hidden: true
hookTitle: 'Modify a PDF template path'
files:
    -
        url: 'https://github.com/PrestaShop/PrestaShop/blob/develop/src/Adapter/PDF/PdfTemplateResolver.php'
        file: src/Adapter/PDF/PdfTemplateResolver.php
locations:
    - 'back office'
type: action
hookAliases:
array_return: false
check_exceptions: false
chain: false
origin: core
description: 'This hook allows to replace a Twig template file used to render PDF files'

---

{{% hookDescriptor %}}

{{< minver v="9.3" title="true" >}}

Called before each block of a PDF document is rendered by the Twig PDF renderer (see [PDF files]({{< relref "/9/modules/concepts/pdf" >}})). Only called when the `pdf_twig_renderer` feature flag is enabled.

## Parameters

```php
[
    'template_name' => $templateName, // Template name, e.g. 'footer' or 'invoice/note-tab'
    'template_path' => &$path,        // Absolute path of the template to render (by reference), null when none exists
]
```

Set `template_path` to the absolute path of another Twig file to render it instead. A path that is not an existing file is ignored, and the theme or core template is rendered.

The replacement template receives the same variables as the template it replaces.

## Call of the Hook in the origin file

```php
$this->hookDispatcher->dispatchWithParameters('actionPdfTemplatePathModifier', [
    'template_name' => $templateName,
    'template_path' => &$path,
]);
```

## Example usage

```php
public function hookActionPdfTemplatePathModifier(array $params): void
{
    if ('invoice/note-tab' === $params['template_name']) {
        $params['template_path'] = __DIR__ . '/views/templates/pdf/invoice/note-tab.html.twig';
    }
}
```

A complete module is available in the [example modules](https://github.com/PrestaShop/example-modules/tree/master/demopdftemplates).
