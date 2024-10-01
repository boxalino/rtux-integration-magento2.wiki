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

### SAMPLE
There already are available samples for additionally-computed properties in your plugin. Check the updates required to activate the export for review_summary information (as of tag: 2.0.12, 3.1.1, 4.1.1)

1. add this to the **propertyHandlers** of `Boxalino\DataIntegrationDoc\Service\Integration\Doc\DocProductHandlerInterface`
```
<item name="review_summary" xsi:type="object">Boxalino\DataIntegration\Service\Document\Product\Attribute\ReviewSummary</item>
```

2. add this to the **dataProviders** of `docProductSchemaDataProviderResolver`
```
<item name="review_summary" xsi:type="object">Boxalino\DataIntegration\Model\DataProvider\Document\Product\ReviewSummary</item>
```

3. add this to **propertyHandlers** of `Boxalino\DataIntegrationDoc\Service\Integration\Doc\DocAttributeHandlerInterface`
```
<item name="extendedAttribute" xsi:type="object">Boxalino\DataIntegration\Service\Document\Attribute\ExtendedAttribute</item>
```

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
5. Follow the logs (test:true) and/or check the loaded doc_product & doc_attribute information in BigQuery

## Code Samples
### Property Handler
See the example of "sku_is_numeric" [**propertyHandler**](https://github.com/boxalino/rtux-integration-magento2/blob/master/Service/DataIntegration/Document/Product/Attribute/SkuIsNumeric.php)

### Data Provider
See the example of "sku_is_numeric" [**dataProvider**](https://github.com/boxalino/rtux-integration-magento2/blob/master/Model/DataIntegration/Document/Product/SkuIsNumeric.php) and [it`s resource](https://github.com/boxalino/rtux-integration-magento2/blob/master/Model/ResourceModel/DataIntegration/Document/Product/SkuIsNumeric.php)

### Property definition (for doc_attribute)
See the example of "sku_is_numeric" [**new property handler**](https://github.com/boxalino/rtux-integration-magento2/blob/master/Service/DataIntegration/Document/Attribute/CustomAttribute.php) and [it`s model](https://github.com/boxalino/rtux-integration-magento2/blob/master/Model/DataIntegration/Document/Attribute/SkuIsNumeric.php)