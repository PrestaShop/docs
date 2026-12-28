`PrestaShop\PrestaShop\Core\Domain\TaxRulesGroup\TaxRule\Command\AddTaxRuleCommand`
_Command responsible for adding a tax rule to a tax rules group. When countryId is 0, the handler creates rules for all active countries._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $taxRulesGroupId`</li>  <li>`$int $countryId`</li>  <li>`$int $taxId`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\TaxRulesGroup\CommandHandler\AddTaxRuleHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\TaxRulesGroup\TaxRule\CommandHandler\AddTaxRuleHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\TaxRulesGroup\TaxRule\CommandResult\AddTaxRuleResult`  |
