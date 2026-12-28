`PrestaShop\PrestaShop\Core\Domain\Search\Command\SearchIndexationCommand`
_Triggers search indexation._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$bool $full = false`</li>  <li>`$?PrestaShop\PrestaShop\Core\Domain\Shop\ValueObject\ShopConstraint $shopConstraint = NULL`</li>  <li>`$?PrestaShop\PrestaShop\Core\Domain\Product\ValueObject\ProductId $productId = NULL`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\Search\CommandHandler\SearchIndexationHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\Search\CommandHandler\SearchIndexationHandlerInterface`</li>  |
| **Return type** |  `void`  |
