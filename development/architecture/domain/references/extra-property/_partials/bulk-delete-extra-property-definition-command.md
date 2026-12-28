`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\Command\BulkDeleteExtraPropertyDefinitionCommand`
_Deletes several core extra property definitions in bulk, optionally dropping their physical SQL columns. Module-owned definitions among the given ids are skipped (aggregated as a BulkExtraPropertyException) rather than stopping the whole batch._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$array $ids`</li>  <li>`$bool $dropColumn = false`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\ExtraProperty\CommandHandler\BulkDeleteExtraPropertyDefinitionHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\CommandHandler\BulkDeleteExtraPropertyDefinitionHandlerInterface`</li>  |
| **Return type** |  `void`  |
