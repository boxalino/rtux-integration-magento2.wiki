The _search context_ is about replacing search view/response with API response blocks.
The Boxalino widget is **search**. The rest of the properties are inherited from the request & Magento2 configurations (hitCount, sorting, facets etc)

> _The content of the response depends 100% on your design and layout blocks desired._
>
> _Before you start, the layout blocks & narrative layout must be defined in Boxalino Intelligence admin._
>
> _If there is no narrative assigned to the choice/widget requested, the response will be empty._

## Integration description
_The **Layout Blocks JSON** & **Narrative Layout JSON** sample is minimalistic. Following this integration, the page title ( `public function getSearchQueryText()` and the main-content **search.result** is being replaced by the Narrative API. These guidelines do not update the default Magento2 catalogsearch_result_index template_

Due to the listing context, the following elements are defined as layout blocks and used in the API layout. 
Templates and block types have been provided as well but the decision to re-use them is up to the integrator:
1. toolbar
2. pagination
3. sorting 

## Steps
In order to enable Boxalino search, the following steps are needed:

### 1. Implement the Boxalino RTUX API ContextInterface
In the most basic integration (ex: [when extending from the provided base ContextAbstract](https://github.com/boxalino/rtux-integration-magento2/blob/master/Model/Api/Request/Context/SearchContext.php) ) - only 3 functions are left to be implemented in order to set:
- the products visibility (as filter values)
- the products category (as filter - depends on the context)
- the return fields (which can be set via layout XML as well)

 Some of the properties to be set/enabled are the ones needed by the _SearchRequestDefinitionInterface_:
1. Subphrases count (default:1)
2. Subphrases products count

The filters list can be changed by rewriting the _addFilters(RequestInterface $request)_ function.

_FYI: the **SearchRequestDefinitionInterface** must be defined on the context due to the nature of the context: search._

### 2. [Create the Search/Result block](https://github.com/boxalino/rtux-integration-magento2/blob/master/Block/Api/Search.php) 
To keep things simple, the default Magento2 Search Result block is used as a parent in order to also ensure a safe fallback strategy.
Due to that, some of the functions had to be rewritten to validate the fallback or to allow you re-use the default template (comments available on the target functions)

In order to replace the content of "search.result", the template is being updated to the [default API block template](https://github.com/boxalino/rtux-magento2/blob/master/view/frontend/templates/api/block.phtml) which will render the response content.
> _This is a recommendation because the **search** narrative layout strategy is for 3 scenarios: some results, subphrases and no results - which is not supported by the default Magento_CatalogSearch::result.phtml template_

### 3. [Update the DI](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L4)


***
## Layout Blocks JSON
_work in progress: facets_

***
## Narrative Layout JSON
_work in progress : facets_