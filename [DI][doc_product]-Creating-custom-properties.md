The presented use-case is for adding more _product attributes to the doc_product export_.

> Check the doc_product data structure [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252149870/doc_product)

## Generic
The integration of the DI layer is 100% customizable. The decision of what product information is exported is configured in di.xml.
The baseline plugin `boxalino/data-integration-magento2` has services that can be extended with minimum code-writing.

1. The services that map M2 data to Boxalino data structure are declared as **propertyHandlers** in `Boxalino\DataIntegrationDoc\Service\Integration\Doc\DocProductHandlerInterface`
2. The _propertyHandler_ uses a _data provider_ (M2 model with a M2 resource) to get data. They are declared as **dataProviders** in the `docProductSchemaDataProviderResolver` service.

You can find the available default property handlers & data providers in the DI repository.
In the case of doc_product export, refer to [doc_product.xml as a sample](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_product.xml) 

### NOTE
Every new property exported must be part of `doc_attribute` export as well. This is a requirement so that the new property is available in the data index and/or used in search/filtering/etc.  

> Check the doc_attribute data structure [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280945/doc_attribute)

## Details
Before continuing, identify what is the property from doc_product schema that will be used to represent your new product information.
a) Are you replacing an existing _property handler_ & _data provider_?
b) Are you creating a new _property handler_ & _data provider_?

If the answer is b) - these are the available services to be extended:
1. `string_attributes` - extend [StringAttributeAbstract](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Document/Product/Attribute/StringAttributeAbstract.php)
2. `numeric_attributes` - extend [NumericAttributeAbstract](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Document/Product/Attribute/NumericAttributeAbstract.php)
3. `localized_string_attributes` - extend [LocalizedStringAttributeAbstract](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Document/Product/Attribute/LocalizedStringAttributeAbstract.php)
4. `localized_numeric_attributes` - extend [LocalizedNumericAttributeAbstract](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Document/Product/Attribute/LocalizedNumericAttributeAbstract.php)

The data provided by the _data provider_ via the `public function _getData() : array` must be of format: `di_id` for entity id (product id) and `<attribute_code>` with the value (for the non-localized properties)

## Steps
1. Create 2 files to represent the _property handler_ (**#1**) and the _data provider_(**#2**)
2. Create the _resource model_(**#3**) to be used in your data provider (#2) 
3. To avoid further integration compatibilities, your services #1 & #2 should extend from the available services
 * Service #1 (property handler) will declare the `public function getResolverType(): string` (which is also **the property code**)
 * Service #2 (data provider) will update the `__construct()` to add a new resource model (#3) and create functions (`public function _getData() : array`) to access the data for each attribute code & property to add to export
4. In your integration layer di.xml, add:
 * service #1 in the list of `propertyHandlers`
 * service #2 in the list of `dataProviders`
5. Notify Boxalino which properties are exported and how they should be considered for further integrations

## Code Samples
### Property Handler
```
<?php declare(strict_types=1);
namespace <your-integration-layer>\Service\Document\Product\Attribute;

use Boxalino\DataIntegration\Service\Document\Product\Attribute\NumericAttributeAbstract;

/**
 * Class NewProductProperty
 *
 * Exports data for a new numeric product property
 *
 * @package Boxalino\DataIntegration\Service\Document\Product\Attribute
 */
class NewProductProperty extends NumericAttributeAbstract
{

    /**
     * @return string
     */
    public function getResolverType(): string
    {
        return "new_product_property";
    }


}
```

### Data Provider
```
<?php declare(strict_types=1);
namespace <your-integration-layer>\Model\DataProvider\Document\Product;

use Boxalino\DataIntegration\Model\DataProvider\Document\Product\ModeIntegrator;
use Boxalino\DataIntegration\Model\ResourceModel\Document\DiSchemaDataProviderResourceInterface;
use <your-integration-layer>\Model\ResourceModel\Document\Product\NewProductProperty as DataProviderResourceModel;

/**
 * Class CustomProperty
 */
class NewProductProperty extends ModeIntegrator
{

    /**
     * @param DataProviderResourceModel | DiSchemaDataProviderResourceInterface $resource
     */
    public function __construct(
        DataProviderResourceModel $resource
    ){
        $this->resourceModel = $resource;
    }

    /**
     * The resource model must provide data as `di_id`->`product-id`, `new_product_property`->`value`
     * @return array
     */
    public function _getData() : array
    {
        return $this->getResourceModel()->getFetchAllByFieldsWebsiteId(
            [
                $this->getDiIdField() => "e.entity_id",
                $this->getAttributeCode() => "e.value"
            ],
            $this->getSystemConfiguration()->getWebsiteId()
        );
    }


}
```
