`PrestaShop\PrestaShop\Core\Domain\Carrier\Command\AddCarrierCommand`
_Command aim to add carrier_

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$string $name`</li>  <li>`$array $localizedDelay`</li>  <li>`$int $grade`</li>  <li>`$string $trackingUrl`</li>  <li>`$bool $active`</li>  <li>`$array $associatedGroupIds`</li>  <li>`$bool $hasAdditionalHandlingFee`</li>  <li>`$bool $isFree`</li>  <li>`$int $shippingMethod`</li>  <li>`$int $rangeBehavior`</li>  <li>`$array $zones`</li>  <li>`$array $associatedShopIds`</li>  <li>`$int $max_width = 0`</li>  <li>`$int $max_height = 0`</li>  <li>`$int $max_depth = 0`</li>  <li>`$float $max_weight = 0`</li>  <li>`$?string $logoPathName = NULL`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\Carrier\CommandHandler\AddCarrierHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\Carrier\CommandHandler\AddCarrierHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\Carrier\ValueObject\CarrierId`  |
