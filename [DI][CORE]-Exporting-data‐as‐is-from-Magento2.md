The presented use-case is for exporting Magento2 data as is (ex: a table from the db, a specific select, etc).
The integration is a Magento2-Adapter to our the DI-SAAS service documented [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/928874497/DI-SAAS+ELT+Flow#The-DI-SAAS--CORE-request)

**The exported information is made available in your account`s GCP core dataset: `bx-bdp-53322.<account>_core.<destination>`**
(if the data is exported for `dev: true` data index, the resource is available in the `bx-bdp-53322.<account>_core.<destination>_dev` table)

**In order for the service to be active, the CORE export-type must be enabled from Magento2 admin, available on tab Full**

## Dependencies
Use the following tags: `boxalino/data-integration-magento2:4.2.0` and `boxalino/data-integration-doc-php:6.1.0`.
Before upgrading to `boxalino/data-integration-magento2:4.x`, **[REVIEW THE CHANGELOG FOR REQUIRED INTEGRATION UPDATES](https://github.com/boxalino/data-integration-magento2/wiki/Changelog#400)**

## Details
Before starting the integration, consider what information from Magento2 DB is required to export. 
Every different resource to be exported to BigQuery will be an indepedent `virtualType` in Magento2`s di.xml.

Consider the following aspects:
1. Only activate the CORE data integration on each website/globally if your ResourceModel (SQL) returns website-specific information (and not something global)

## Steps
1. Create a _model_ (known as `dataProvider`, #1) 
2. Create a _resource model_(**#2**) to be used in your data provider (#1) (it will be used to access data from M2 DB)
3. Update the di.xml with the CLI command & virtual types
4. Enable the CORE export type (`boxalino_di_F` > `core` > 1) in Magento2 ADMIN (Data Integration section > Full Data Integration tab > Core)
5. Execute the command `php bin/magento boxalino:di:core` and monitor the logs (enable the logs from Magento2 ADMIN > Data Integration section > Credentials tab > Is Test > Enable)
6. Notify Boxalino which resources/tables are exported and how they should be considered for further integrations

## Code Samples

### di.xml update

[Complete di-saas core integration in your di.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-saas_core.xml)

```
    <preference for="Boxalino\DataIntegrationDoc\Service\Integration\CoreIntegrationHandlerInterface" type="Boxalino\DataIntegration\Service\Integration\CoreIntegrationHandler"/>
    <type name="Boxalino\DataIntegrationDoc\Service\Integration\CoreIntegrationHandlerInterface">
        <arguments>
            <argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Core\Logger</argument>
            <argument name="timeout" xsi:type="number">300</argument>
            <argument name="docHandlers" xsi:type="array">
                <item name="eavttribute" xsi:type="object"><your-integration-layer>\Service\Document\Core\EavAttribute</item>
            </argument>
        </arguments>
    </type>
    <virtualType name="<your-integration-layer>\Service\Document\Core\EavAttribute" type="Boxalino\DataIntegration\Service\Document\Core\DocHandler">
        <arguments>
            <argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Core\Logger</argument>
            <argument name="dataProvider" xsi:type="object"><your-integration-layer>\Model\Di\Core\EavAttribute</argument>
            <argument name="type" xsi:type="string">attribute</argument>
            <argument name="destination" xsi:type="string">doc_attribute_eav</argument>
        </arguments>
    </virtualType>
```

### Data Provider
```
<?php declare(strict_types=1);
namespace <your-integration-layer>\Model\DataProvider\Di\Core\EavAttribute;

use Boxalino\DataIntegration\Service\Document\DiSystemConfigurationTrait;
use Boxalino\DataIntegrationDoc\Framework\Util\DiIntegrationConfigurationInterface;
use Boxalino\DataIntegrationDoc\Service\Integration\Doc\DataProviderInterface;
use <your-integration-layer>\Model\ResourceModel\Di\Core\EavAttribute as DataProviderResourceModel;

class EavAttribute implements DiIntegrationConfigurationInterface,
    DataProviderInterface
{

    use DiSystemConfigurationTrait;

    /**
     * @var ResourceModel
     */
    protected $resourceModel;

    public function __construct(
       ResourceModel $resource
    ) {
        $this->resourceModel = $resource;
    }

    /**
     * @return array
     */
    public function getData(): array
    {
        return $this->getResourceModel()->getFetchAll();
    }

}
```
