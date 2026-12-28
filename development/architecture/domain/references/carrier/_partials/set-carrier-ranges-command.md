`PrestaShop\PrestaShop\Core\Domain\Carrier\Command\SetCarrierRangesCommand`
_Command aim to edit carrier range_

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $carrierId`</li>  <li>`$array $ranges`</li>  <li>`$PrestaShop\PrestaShop\Core\Domain\Shop\ValueObject\ShopConstraint $shopConstraint`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\Carrier\CommandHandler\SetCarrierRangesHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\Carrier\CommandHandler\SetCarrierRangesHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\Carrier\ValueObject\CarrierId`  |
