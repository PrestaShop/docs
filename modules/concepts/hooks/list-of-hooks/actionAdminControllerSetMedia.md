---
Title: actionAdminControllerSetMedia
hidden: true
hookTitle: ''
files:
    -
        url: 'https://github.com/PrestaShop/PrestaShop/blob/9.2.x/classes/controller/AdminController.php'
        file: classes/controller/AdminController.php
    -
        url: 'https://github.com/PrestaShop/PrestaShop/blob/9.2.x/src/PrestaShopBundle/Twig/Component/HeadTag.php'
        file: src/PrestaShopBundle/Twig/Component/HeadTag.php
locations:
    - 'back office'
type: action
hookAliases: 
hasExample: true
array_return: false
check_exceptions: false
chain: false
origin: core
description: ''

---

{{% hookDescriptor %}}

## Call of the Hook in the origin file

```php
Hook::exec('actionAdminControllerSetMedia')
```

## Example implementation
This hook has been implemented as an example in our 
[modules examples repository - demoextendgrid](https://github.com/PrestaShop/example-modules/tree/master/demoextendgrid).

{{% callout type="warning" %}}
In PrestaShop 9, this hook is dispatched from a Twig component on migrated Symfony pages, where `$this->context->controller` is an instance of `PrestaShop\PrestaShop\Core\Context\LegacyControllerContext` rather than a subclass of `Controller` / `AdminController`.

- Do not guard this hook with `$this->context->controller instanceof AdminController` (or `Controller`), as it evaluates to `false` on migrated Back Office pages.
- `addJqueryPlugin()` and `addJqueryUI()` are not available on `LegacyControllerContext`. Use `addJS()` and `addCSS()` instead, and read `$controller->controller_name` (or `$controller->php_self`) to identify the current page:

```php
public function hookActionAdminControllerSetMedia(): void
{
    $controller = $this->context->controller;
    if ($controller === null || !in_array($controller->controller_name, ['AdminProducts', 'AdminOrders'], true)) {
        return;
    }

    $controller->addCSS($this->_path . 'views/css/admin.css');
    $controller->addJS($this->_path . 'views/js/admin.js');
}
```
{{% /callout %}}
