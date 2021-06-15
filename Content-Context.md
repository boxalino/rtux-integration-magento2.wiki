In the Boxalino ecosystem, **_content_** refers to any other data type (voucher, blogs, campaigns, banners, etc) which is integrated with the help of the narrative API.

#### Review the documentation for [content integration](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/662536193/Transformer)

> _The content of the response depends 100% on your design and layout blocks desired._
>
> _Before you start, the layout blocks & narrative layout must be defined in Boxalino Intelligence admin._
>
>  **The Layout Blocks JSON & Narratives JSON from this page can be used as base.**
>
> _If there is no narrative assigned to the choice/widget requested, the response will be empty._

## Integration description
_In the **Layout Blocks JSON** & **Narrative Layout JSON** sample provided , a "read" widget (a list of blogs) will be added to the page (user account)._

**The provided JSON samples for the Narrative layout and the Layout blocks must be imported in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-magento2/wiki/Boxalino-Intelligence-Admin)**

## Steps

### 1. Identify the Layout Requirements
This is based 100% on your assigned feature integration task specifications. Identify the required layout, recognize the needed Layout Blocks segments, templates and data.

#### If you are uncertain on how to start, [read the Layout Integration Guide on Confluence](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716634/Integration+Guide+with+default+Narratives)

> For this sample, the Layout blocks and Layout is a mix of 2 elements: working with a _generic collection item_ (bx-hit) and working with the _block_ API element to access properties.


### 2. Prepare the templates for the designed layout blocks.
For the blog list sample, there are 2 different lists displayed in 2 different ways (via collection or via API block response). The following templates are used:
- [the title (h3)](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/view/frontend/templates/api/element/title-h3.phtml)
- [a loop/list to render child blocks](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/view/frontend/templates/api/element/content/list.phtml) 
- [an item view](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/view/frontend/templates/api/element/content/item.phtml) which will show how to access properties from the bx-hit API element
- [a block-item view](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/view/frontend/templates/api/element/content/block.phtml) in which the properties are accessed directly from the Layout Block (block) API response, based on the declared JSON schema.

### 3. Implement the Boxalino RTUX API ContextInterface
**This is a generic step for any feature integration**

As it is the most basic integration (ex: [when extending from the provided base ContextAbstract](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/Model/Api/Request/Context/BlogContext.php) ) - only 3 functions are left to be implemented in order to set:
- the products visibility (if needed)
- the products category (as filter - depends on the context)
- the return fields (which can be set via layout XML as well)

**The filters list should include the filters for your OWN content logic by rewriting the _addFilters(RequestInterface $request)_ function.**

**The returnFields must be set based on the required content for your display.**

### 4. [Create the Magento2 block](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/Block/Api/Blog.php) 
The Magento2 block can be generic and can be re-usable. **Make sure to set the groupBy of the relevant field for your data context**.
The API request is done on `protected function _prepareLayout()`.

### 5. Use the block in a [layout XML](https://github.com/boxalino/rtux-integration-magento2/blob/2.0.0/view/frontend/layout/customer_account_index.xml#L4) or for widget definitions, etc

When using the block, make sure to set the widget, hitCount, groupBy and the return fields (if desired).
These properties are required on the ContextInterface object (step #2).

For this use-case it has been used [the generic template](https://github.com/boxalino/rtux-magento2/blob/2.0.0/view/frontend/templates/api/block.phtml) from RTUX Magento2 which will render the content of the JSON API response in a loop.


