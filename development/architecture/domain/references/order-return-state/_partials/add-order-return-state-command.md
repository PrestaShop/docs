`PrestaShop\PrestaShop\Core\Domain\OrderReturnState\Command\AddOrderReturnStateCommand`
_Adds new order return state with provided data_

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$array $localizedNames`</li>  <li>`$string $color`</li>  <li>`$bool $isCancellingReturn = false`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\OrderReturnState\CommandHandler\AddOrderReturnStateHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\OrderReturnState\CommandHandler\AddOrderReturnStateHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\OrderReturnState\ValueObject\OrderReturnStateId`  |
