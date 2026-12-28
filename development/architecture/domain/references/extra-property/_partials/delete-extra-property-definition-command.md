`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\Command\DeleteExtraPropertyDefinitionCommand`
_Deletes an extra property definition row and optionally drops its physical SQL column. Only core definitions (module_name = null) can be deleted via the BO UI. The handler rejects the command for module-owned definitions._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $id`</li>  <li>`$bool $dropColumn = false`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\ExtraProperty\CommandHandler\DeleteExtraPropertyDefinitionHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\CommandHandler\DeleteExtraPropertyDefinitionHandlerInterface`</li>  |
| **Return type** |  `void`  |
