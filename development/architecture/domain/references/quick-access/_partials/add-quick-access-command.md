`PrestaShop\PrestaShop\Core\Domain\QuickAccess\Command\AddQuickAccessCommand`
_Creates a quick access link. Handler must enforce uniqueness by link URL since there is no DB UNIQUE KEY on the column._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$array $localizedNames`</li>  <li>`$string $link`</li>  <li>`$bool $newWindow`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\QuickAccess\CommandHandler\AddQuickAccessHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\QuickAccess\CommandHandler\AddQuickAccessHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\QuickAccess\ValueObject\QuickAccessId`  |
