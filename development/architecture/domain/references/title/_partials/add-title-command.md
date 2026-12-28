`PrestaShop\PrestaShop\Core\Domain\Title\Command\AddTitleCommand`
_Creates title with provided data_

| Command details            |    |
| -------------------------- | -- |
| **Constructor parameters** | <ul> <li>`$array $localizedNames`</li>  <li>`$int $gender`</li>  <li>`$?Symfony\Component\HttpFoundation\File\UploadedFile $imgFile = NULL`</li>  <li>`$?int $imgWidth = NULL`</li>  <li>`$?int $imgHeight = NULL`</li> </ul> |
| **Handler class**          | `PrestaShop\PrestaShop\Adapter\Title\CommandHandler\AddTitleHandler`  <p> Implements: </p> <ul>  <li>`PrestaShop\PrestaShop\Core\Domain\Title\CommandHandler\AddTitleHandlerInterface`</li>  |
| **Return type** |  `PrestaShop\PrestaShop\Core\Domain\Title\ValueObject\TitleId`  |
