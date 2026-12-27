---
Title: actionAdminDuplicateDiscountAfter
hidden: true
hookTitle: ''
files:
    -
        url: 'https://github.com/PrestaShop/PrestaShop/blob/9.2.x/src/Adapter/Discount/Update/DiscountDuplicator.php'
        file: src/Adapter/Discount/Update/DiscountDuplicator.php
locations:
    - 'back office'
type: action
hookAliases: 
array_return: false
check_exceptions: false
chain: false
origin: core
description: ''

---

{{% hookDescriptor %}}

## Call of the Hook in the origin file

```php
$this->hookDispatcher->dispatchWithParameters(
            'actionAdminDuplicateDiscountAfter',
            ['id_discount' => $oldDiscountId, 'id_discount_new' => $newDiscountId->getValue()]
        );
```
