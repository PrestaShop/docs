`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\Command\UpdateExtraPropertyDefinitionCommand`
_Updates editable metadata for a core extra property definition. Structural fields (entity_name, property_name, type, scope) are intentionally absent: changing them implies moving storage tables / converting data, which is not supported without unregister + register. nullable, size, enumValues and sqlIndex ARE editable, but only in the non-destructive direction (relaxing nullable, increasing size, adding enum values, changing the index strategy). The registry (ExtraPropertyRegistry::hasStorageChanges()) refuses any destructive attempt and the write simply fails. Use a builder pattern: construct with the id, then call setters as needed._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $id`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\ExtraProperty\CommandHandler\UpdateExtraPropertyDefinitionHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\CommandHandler\UpdateExtraPropertyDefinitionHandlerInterface`</li>  |
| **Return type** |  `void`  |
