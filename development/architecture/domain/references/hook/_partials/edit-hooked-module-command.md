`PrestaShop\PrestaShop\Core\Domain\Hook\Command\EditHookedModuleCommand`
_Edits an existing module-hook registration: moves to a new hook and/or updates exception pages._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $moduleId`</li>  <li>`$int $hookId`</li>  <li>`$int $newHookId`</li>  <li>`$array $exceptions = array (
)`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\Hook\CommandHandler\EditHookedModuleCommandHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\Hook\CommandHandler\EditHookedModuleCommandHandlerInterface`</li>  |
| **Return type** |  `void`  |
