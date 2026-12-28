`PrestaShop\PrestaShop\Core\Domain\OrderReturn\Command\BulkDeleteProductsFromOrderReturnCommand`
_Removes several product rows from a merchandise return atomically, in the same form submit as the rest of the edit page. Backs the deferred-delete UI introduced by Issue #27628._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $orderReturnId`</li>  <li>`$array $stagedProductRows`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\OrderReturn\CommandHandler\BulkDeleteProductsFromOrderReturnHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\OrderReturn\CommandHandler\BulkDeleteProductsFromOrderReturnHandlerInterface`</li>  |
| **Return type** |  `void`  |
