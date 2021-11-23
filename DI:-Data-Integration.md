**The Magento2 Data Integration Layer is available as a stand-alone repository & plugin https://github.com/boxalino/data-integration-magento2**

> The use of the Data Integration Layer requires to use the samples & guidelines newer than **tag 3.0.0** of the Integration Layer Guidelines https://github.com/boxalino/rtux-integration-magento2/tree/3.0.0. This will, respectively, update the Framework Layer (rtux-magento2) to version ~2.4.0

**The complete documentation is available on the [data-integration-magento2 wiki page](https://github.com/boxalino/data-integration-magento2/wiki/Integration)**

## Integration Mode
The integration mode refers to the integration strategy:
1. **Full**    : the full content for the given type and the adjacent documents required for it.
2. **Delta**   : partial content for the given type, based on the _sync check_ (when was the last sync)
3. **Instant** : targeted content update (special fields with high impact on real-time response), based on the changed _ids_. **_!!!Requires integration review & test by the client!!!_**

## Integration Type
The integration type refers to the content to be synchronized:
1. Product
2. Order
3. User

For other integration types (blogs, etc) from 3rd party sources, please review the [**Transformer service documentation**](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/662536193/Transformer)


***

## Service Update

### Review the data mapping information https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/596803624/Data+Integration+Layer#Data-Mapping

***

## INTEGRATION
Due to the custom nature of the data integration, the used interfaces are to be defined in the **Boxalino Integration layer** repository from the project`s codebase.

For a generic out-of-the-box integration, the following aspects are to be configured:
https://github.com/boxalino/rtux-integration-shopware/tree/3.1.0/src/Resources/config/services/di

### Console Command
There are 2 ways to ensure that the full & delta running daily:

`` php bin/magento boxalino:di:full:product``

>The available commands, once integrated, follow the pattern **boxalino:di:_mode_:_type_**

### More Information
Check the wiki pages from the **Data Integration Layer** repository on:
1. [Full Data Integration](https://github.com/boxalino/data-integration-magento2/wiki/Integration:-Full)
2. [Delta Data Integration](https://github.com/boxalino/data-integration-magento2/wiki/Integration:-Delta)
3. [Instant Updates](https://github.com/boxalino/data-integration-magento2/wiki/Integration:-Instant-Update)

**For generic integration options reviews and purpose, use the [Integration Strategies confluence page](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies)**

## Requirements
### Product Data Integration
#### Full
One full data integration per day
#### Delta 
One delta per hour or as often as every 5-10-30min (project-based)
#### Instant (optional)
In case your project is sensitive to data updates (stock, price, categories), activate the instant data updates.

### Order Data Integration
#### Full
One full data integration with the initial setup
#### Delta 
**MINIMUM** One delta per day (to update the order status)
**DESIRED** A delta per hour (if subscribers are active)

### User Data Integration
#### Full
One full data integration with the initial setup
#### Delta 
One delta per day (to add new users or update the existing ones)

