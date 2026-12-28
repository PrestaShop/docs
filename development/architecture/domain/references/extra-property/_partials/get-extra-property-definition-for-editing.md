`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\Query\GetExtraPropertyDefinitionForEditing`
_Retrieves all data for an extra property definition for use in the BO edit form. Returns an EditableExtraPropertyDefinition DTO including structural fields (entity_name, property_name, type, scope, size, sql_index) which are shown as read-only in the edit form, plus all editable metadata._

| Query details              |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$int $id`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\ExtraProperty\QueryHandler\GetExtraPropertyDefinitionForEditingHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\ExtraProperty\QueryHandler\GetExtraPropertyDefinitionForEditingHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\ExtraProperty\QueryResult\EditableExtraPropertyDefinition`  |
