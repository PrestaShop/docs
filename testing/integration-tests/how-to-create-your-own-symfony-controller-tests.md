---
title: How to create your own symfony controller tests
menuTitle: Creating your own symfony controller tests
weight: 30
aliases:
  - /9/testing/how-to-create-your-own-symfony-controller-tests/
---

# How to create your own symfony controller tests or add tests to PrestaShop

If you create your own Modern (symfony) controllers or if you plan on migrating a legacy controller, you can create
tests to cover parts of HTTP layer aka symfony functional tests.

## Creating a functional test

A controller test boots the back office kernel, sends a request with Symfony's `KernelBrowser` and checks the response. Base your test class on Symfony's `WebTestCase`, and use the two traits of the PrestaShop test suite:

* `Tests\Integration\Utility\ContextMockerTrait`: saves the legacy context before the test class and restores it afterwards. Its `mockContext()` method fills the context with the values a request needs.
* `Tests\Integration\Utility\LoginTrait`: logs in the `test@prestashop.com` employee of the test database, so the request passes the back office firewall.

For instance:

```php
<?php

declare(strict_types=1);

namespace Tests\Integration\PrestaShopBundle\Controller\Admin\Foo;

use Symfony\Bundle\FrameworkBundle\KernelBrowser;
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\RouterInterface;
use Tests\Integration\Utility\ContextMockerTrait;
use Tests\Integration\Utility\LoginTrait;

class BarControllerTest extends WebTestCase
{
    use ContextMockerTrait;
    use LoginTrait;

    protected KernelBrowser $client;

    protected RouterInterface $router;

    protected function setUp(): void
    {
        parent::setUp();
        self::mockContext();

        $this->client = self::createClient();
        $this->loginUser($this->client);
        $this->router = self::$kernel->getContainer()->get('router');
    }

    public function testIndexAction(): void
    {
        $this->client->request('GET', $this->router->generate('admin_bar_index'));

        $this->assertEquals(Response::HTTP_OK, $this->client->getResponse()->getStatusCode());
    }
}
```

The `tests/Integration/phpunit.xml` configuration sets `KERNEL_CLASS` to `AdminKernel`, so `createClient()` boots the back office kernel. See [`TitleControllerTest`](https://github.com/PrestaShop/PrestaShop/blob/9.2.x/tests/Integration/PrestaShopBundle/Controller/Admin/Configure/ShopParameters/TitleControllerTest.php) for a complete example.

For a page with a grid, extend `Tests\Integration\PrestaShopBundle\Controller\GridControllerTestCase` instead: it creates the client, logs in, and provides helpers to read the grid rows, filter them and run row or bulk actions. `FormGridControllerTestCase` adds helpers to submit the creation and edition forms.

To run your tests, see [How to execute Integration Tests]({{< relref "/9/testing/integration-tests/how-to-execute-tests" >}}).

Find out more in [Symfony's documentation on application tests](https://symfony.com/doc/6.4/testing.html#application-tests).
