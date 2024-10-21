The presented use-case is for exporting Magento2 data as is (ex: a table from the db, a specific select, etc).
The integration is a Magento2-Adapter to our the DI-SAAS service documented [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/928874497/DI-SAAS+ELT+Flow#The-DI-SAAS--CORE-request)

**The exported information is made available in your account`s GCP core dataset: `bx-bdp-53322.<account>_core.<destination>`**
(if the data is exported for `dev: true` data index, the resource is available in the `bx-bdp-53322.<account>_core.<destination>_dev` table)

**In order for the service to be active, the CORE export-type must be enabled from Magento2 admin, available on tabs for Full & Delta)**

## Details
Before starting the integration, consider what information from Magento2 DB is required to export. 
Every different resource to be exported to BigQuery will be an indepdent `virtualType`.

Consider the following aspects:
1. Only activate the CORE data integration on each website/globally if your ResourceModel (SQL) returns website-specific information (and not something global)

## Steps
1. Create a _mode_ (known as `dataProvider`, #1) 
2. Create a _resource model_(**#2**) to be used in your data provider (#1) (it will be used to access data from M2 DB)
3. 
4. In your integration layer di.xml, declare:
 * the use of `Boxalino\DataIntegration\Service\Document\Attribute\EavAttribute` with service #1
 * the use of `Boxalino\DataIntegration\Model\DataProvider\Document\Attribute\EavAttribute` with service #2
5. Notify Boxalino which properties are exported and how they should be considered for further integrations

## Code Samples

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
