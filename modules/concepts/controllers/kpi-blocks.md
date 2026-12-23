---
title: KPI block in Admin pages
weight: 4
---

# How to add a KPI block in admin pages
{{< minver v="1.7.5" title="true" >}}

A KPI block (also called KPI row) is shown here:

{{< figure src="../img/kpi-block.png" title="KPI Block" >}}

You can follow these steps to easily add a KPI row to a modern page:

* Define your KPI classes:
  * You can use one of existing KPI classes, from `PrestaShop\PrestaShop\Adapter\Kpi` namespace,
  * You can create new classes - they must implement the `PrestaShop\PrestaShop\Core\Kpi\KpiInterface`
* Define a KPI row factory service in `src/PrestaShopBundle/Resources/config/services/core/kpi.yml`

    Example from translations page:
    ```yaml
    prestashop.core.kpi_row.factory.translations_page:
        class: PrestaShop\PrestaShop\Core\Kpi\Row\HookableKpiRowFactory
        arguments:
            - - '@prestashop.adapter.kpi.enabled_languages'
              - '@prestashop.adapter.kpi.main_country'
              - '@prestashop.adapter.kpi.translations'
            - '@prestashop.core.hook.dispatcher'
            - 'translations'
    ```
    
    {{% notice note %}}The first argument is the list of KPIs built into the KPI row, it accepts any number of KPIs. The last argument is the KPI row identifier, used to name the hook described in [Alter an existing Kpi row](#alter-an-existing-kpi-row).
    {{% /notice %}}

* Build the KPI row in your controller's action and pass it to the Twig template:

    ```php
    <?php
    public function showSettingsAction(
        Request $request,
        // Inject the KPI row factory service
        #[Autowire(service: 'prestashop.core.kpi_row.factory.your_page')]
        HookableKpiRowFactory $kpiRowFactory
    ): Response {
        return $this->render('@Modules/yourmodule/views/templates/admin/settings.html.twig', [
            // Assign the built KPI row to the view
            'kpiRow' => $kpiRowFactory->build(),
            ...
        ]);
    }
    ```

* The final step is to render the KPI row with Twig, using `renderKpiRow` method from `CommonController` and passing it to the previously assigned `kpiRow` variable:
    ```twig
    {# This also works in Admin module controllers #}
    {% block translations_kpis_row %}
        <div class="row">
            {{ render(controller(
                'PrestaShopBundle\\Controller\\Admin\\CommonController::renderKpiRowAction',
                { 'kpiRow': kpiRow }
            )) }}
        </div>
    {% endblock %}
    ```

## Alter an existing Kpi row
{{< minver v="1.7.6" title="true" >}}

A hook allows you to alter the list of an existing Kpi row of the Back Office.

This hook is dynamic and is dispatched after the *Kpi row identifier*.

For instance, with a Kpi row identified by "foo":

```php
<?php
// we are in a module
public function hookActionFooKpiRowModifier(array $params)
{
    var_dump($params['kpis']); // access the complete list

    unset($params['kpis'][0]); // remove the first item

    $params['kpis'][] = new YourOwnKpi(...);
}
```
