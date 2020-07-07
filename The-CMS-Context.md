The CMS context can be used on any page in your e-shop.
The content of the response depends 100% on your design and layout blocks desired.

Before you start, the layout blocks & narrative layout must be defined in Boxalino Intelligence admin.
If there is no narrative assigned to the choice/widget requested, the response will be empty.

_In the sample provided, a "home" widget will be added to the home page (ex: a list of products)._

In order to add a CMS block or create a CMS page containing an API request, the following steps are needed:

### 1. Prepare the templates for the designed layout blocks.
For the product list sample, it has been configured to show:
- [the title (h3)](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/templates/api/element/title-h3.phtml)
- [a listing](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/templates/api/catalog/product/listing.phtml) with dynamic [product items](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/templates/api/catalog/product/list/item.phtml).

### 2. Implement the Boxalino RTUX API ContextInterface
In the most basic integration (ex: [when extending from the provided base ContextAbstract](https://github.com/boxalino/rtux-integration-magento2/blob/master/Model/Api/Request/Context/CmsContext.php) ) - only 3 functions are left to be implemented in order to set:
- the products visibility (as filter values)
- the products category (as filter - depends on the context)
- the return fields (which can be set via layout XML as well)

The filters list can be changed by rewriting the _addFilters(RequestInterface $request)_ function.

_FYI: the request definition must be defined on the context. For the CMS context scenario - where there is no search query/subphrases or other context-specific properties required - the ListingRequestDefinitionInterface is sufficient. Based on your requirements, a different request definition can be used._

### 3. [Create the CMS block](https://github.com/boxalino/rtux-integration-magento2/blob/master/Block/Api/Cms.php) 
The CMS block can be generic and can be re-usable. 
The API request is done on __prepareLayout_.

### 4. Use the block in a [layout XML](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/layout/cms_page_view_selectable_home_RTUX.xml#L5) or for widget definitions, etc
When using the block, make sure to set the widget, hitCount, groupBy and the return fields (if desired).
These properties are required on the ContextInterface object (step #1).

For this use-case it has been used [the generic template](https://github.com/boxalino/rtux-magento2/blob/master/view/frontend/templates/api/block.phtml) from RTUX Magento2 which will render the content of the JSON API response in a loop.