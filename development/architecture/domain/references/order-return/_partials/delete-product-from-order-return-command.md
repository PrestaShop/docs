`PrestaShop\PrestaShop\Core\Domain\OrderReturn\Command\DeleteProductFromOrderReturnCommand`
_Removes a single product row from a merchandise return. Handler enforces the legacy parity rule: the last remaining product line cannot be deleted._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $orderReturnId`</li>  <li>`$int $orderDetailId`</li>  <li>`$int $customizationId = 0`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\OrderReturn\CommandHandler\DeleteProductFromOrderReturnHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\OrderReturn\CommandHandler\DeleteProductFromOrderReturnHandlerInterface`</li>  |
| **Return type** |  `void`  |
