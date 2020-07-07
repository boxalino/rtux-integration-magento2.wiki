The _navigation context_ is about replacing category views with API response blocks.
The Boxalino widget is **navigation** and other properties are inherited from the request & Magento2 configurations (hitCount, sorting, facets etc)

> _The content of the response depends 100% on your design and layout blocks desired._
>
> _Before you start, the layout blocks & narrative layout must be defined in Boxalino Intelligence admin._
>
> _If there is no narrative assigned to the choice/widget requested, the response will be empty._

## Integration description

_The **Layout Blocks JSON** & **Narrative Layout JSON** sample is minimalistic. Following this integration, the content for **product_list** is being replaced by the Narrative API. These guidelines do not update the default Magento2 catalog_category_view template_

Due to the listing context, the following elements are defined as layout blocks and used in the API layout. 
Templates and block types have been provided as well but the decision to re-use them is up to the integrator:
1. toolbar
2. pagination
3. sorting 

## Steps
In order to enable Boxalino navigation, the following steps are needed:

### 1. Implement the Boxalino RTUX API ContextInterface
In the most basic integration (ex: [when extending from the provided base ContextAbstract](https://github.com/boxalino/rtux-integration-magento2/blob/master/Model/Api/Request/Context/NavigationContext.php) ) - only 3 functions are left to be implemented in order to set:
- the products visibility (as filter values)
- the products category (as filter - depends on the context)
- the return fields (which can be set via layout XML as well)

The filters list can be changed by rewriting the _addFilters(RequestInterface $request)_ function.

_FYI: the **ListingRequestDefinitionInterface** must be defined on the context due to the nature of the context: listing._

### 2. [Create the Navigation/VIew block](https://github.com/boxalino/rtux-integration-magento2/blob/master/Block/Api/Navigation.php) 
To keep things simple, the default Magento2 Catalog Category View block is used as a parent in order to also ensure a safe fallback strategy.
As always, [the required context definition properties](https://github.com/boxalino/rtux-integration-magento2/blob/master/Block/Api/Product/Related.php#L116) must be set: widget, hit count and *product item id*.

In order to replace the content of "product_list", the function is rewritten:
`public function getProductListHtml()`

In it`s place, the *default response block* is rendered, having all the API response content set.
https://github.com/boxalino/rtux-integration-magento2/blob/master/Block/Api/Navigation.php#L95

### 3. [Update the DI](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L3)


***
## Layout Blocks JSON
_work in progress: facets_

***
## Narrative Layout JSON
_work in progress : facets_