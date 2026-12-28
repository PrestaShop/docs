`PrestaShop\PrestaShop\Core\Domain\Country\Command\EditCountryCommand`
_Edits an existing country with the provided data. All non-id fields are optional: only the values explicitly set via setters are persisted by the handler, null means &quot;don&#039;t change&quot;. Setters are kept (instead of property promotion) because the data handler builds the command progressively from the form payload._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $countryId`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\Country\CommandHandler\EditCountryHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\Country\CommandHandler\EditCountryHandlerInterface`</li>  |
| **Return type** |  `void`  |
