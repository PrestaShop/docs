`PrestaShop\PrestaShop\Core\Domain\ImageSettings\Command\AddImageTypeCommand`
_Adds new image type with provided data._

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$string $name`</li>  <li>`$int $width`</li>  <li>`$int $height`</li>  <li>`$bool $products`</li>  <li>`$bool $categories`</li>  <li>`$bool $manufacturers`</li>  <li>`$bool $suppliers`</li>  <li>`$bool $stores`</li>  <li>`$string $imageFitment = ImageFitment::FIT`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Core\Domain\ImageSettings\CommandHandler\AddImageTypeHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\ImageSettings\CommandHandler\AddImageTypeHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\ImageSettings\ValueObject\ImageTypeId`  |
