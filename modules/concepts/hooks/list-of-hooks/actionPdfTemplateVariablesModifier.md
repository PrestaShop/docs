---
Title: actionPdfTemplateVariablesModifier
hidden: true
hookTitle: 'Modify PDF template variables'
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
description: 'This hook allows to modify the variables passed to a Twig template used to render PDF files'

---

{{% hookDescriptor %}}

{{< minver v="9.3" title="true" >}}

Called before each block of a PDF document is rendered by the Twig PDF renderer (see [PDF files]({{< relref "/9/modules/concepts/pdf" >}})). Only called when the `pdf_twig_renderer` feature flag is enabled.

## Parameters

```php
[
    'template_name' => $templateName, // Template name, e.g. 'footer' or 'invoice/product-tab'
    'variables' => &$variables,       // Variables passed to the template (by reference)
]
```

Add, change or remove entries of `variables`. The values are escaped by Twig when the template prints them, unless the template uses the `raw` filter.

## Call of the Hook in the origin file

```php
$this->hookDispatcher->dispatchWithParameters('actionPdfTemplateVariablesModifier', [
    'template_name' => $templateName,
    'variables' => &$variables,
]);
```

## Example usage

```php
public function hookActionPdfTemplateVariablesModifier(array $params): void
{
    if ('footer' !== $params['template_name']) {
        return;
    }

    $params['variables']['free_text'] = trim(($params['variables']['free_text'] ?? '') . ' Thank you for shopping with us!');
}
```

A complete module is available in the [example modules](https://github.com/PrestaShop/example-modules/tree/master/demopdftemplates).
