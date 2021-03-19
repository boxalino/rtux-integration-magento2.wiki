Boxalino Winning Interactions platform is provided through Boxalino Narrative API: a REST API supporting a configurable JSON data structure as input and output.

This repository provides you samples of how to access to this API through the [framework layer](https://github.com/boxalino/rtux-magento2). You will therefore not need to access the API directly.

The Boxalino Real Time User Experience (RTUX) Integration repository consists of integration guidelines aiming to assist the integration teams assigned with the Boxalino project. It will provide code samples to the most commonly used default requests which covers the vast majority of cases for the typical Boxalino integration.

For your information, here is the official [Narrative API Technical References](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference).

**If you are new to using Boxalino in a Magento 2 environment, please have first a look at our introduction documentation [here](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/392396801/Magento+2)


Before continuing, make sure that:
1. a narrative API endpoint has been provided for the Boxalino account 
2. the Boxalino account has an active data index (be it development or production)
3. the working setup is using the appropriate configurations (dev/test flags, API key, account name, etc)

The API can be directly called by following [the official **Narrative API Technical References**](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference)

## Before you start
Before trying to make any API call, make sure you have followed these steps:

1. Make sure you have received your access credentials (Account, API key (dev/prod), API secret (dev/prod), JS API Server Key, REST API Url, Password (exporter/admin))
2. [Install the data exporter](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/392396801/Magento+2#Setup-for-the-Data-Exporter-Layer-%5BinlineCard%5D)
3. Execute a full product data export successfully (either in the development or the production data index) as explained here: [Configure the data exporter](https://github.com/boxalino/exporter-magento2/wiki) 
4. Complete the general configurations of the [framework layer](https://github.com/boxalino/rtux-magento2): [Configurations](https://github.com/boxalino/rtux-magento2/wiki/Configurations) 
5. Enable the JavaScript tracker in the [framework layer](https://github.com/boxalino/rtux-magento2): [Tracker](https://github.com/boxalino/rtux-integration-magento2/wiki/Tracker)
6. Declare the [Response Registry](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L10) (used to store the API response and access it for further blocks & layout regions)
7. Declare the [Sorting interface](https://github.com/boxalino/rtux-integration-magento2/wiki/Sorting) 
8. Get acquainted with our back-end: [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-shopware/wiki/Boxalino-Intelligence-Admin) 

**We recommend that you do a go-live already when you have completed these 8 points without any API calls integrated, so that Boxalino can prepare your Data Science Ecosystem environment and start to collect statistics (particularly important if your first project includes search).**

Optionally, you can use the [tag version 1.0.0.1](https://github.com/boxalino/rtux-integration-magento2/tree/1.0.0.1) as an idea on what is the base of the integration layer.

## Integration order
For an organic migration to the Boxalino eco-system, we recommend the integration order as described on [the Features Integration wiki](https://github.com/boxalino/rtux-integration-magento2/wiki/Features-Integration)

Keep in mind that before any API request can be done:
1. the [data index](https://github.com/boxalino/exporter-magento2/wiki/SOLR-data-indexes) must exist
2. if you exported data in dev, you must set the request parameter dev = true, if you have exported the data in prod, you must set it to false
3. the narratives must exist in [Intelligence Admin](https://github.com/boxalino/rtux-integration-magento2/wiki/Boxalino-Intelligence-Admin)
4. if you have published your narratives in the admin, you can set the request parameter test = false, but if you only click on test, you must set it to true (5 minutes cache apply). 

### WPO logic
`[{"id":0,"useCaseModelSource":"library","useCaseModelId":14,"useCaseModelVersion":1,"useCaseModelSubVersion":1,"name":"filter on the brand","order":"2","orGroup":null,"fromIndex":-1,"toIndex":-1,"maxWeight":null,"variant":"","scope":"local","overwriteLevel":1,"overwriteLabel":[null],"globalTargetTags":[null],"active":true,"parameters":[{"name":"field","value":{"format":"FieldParameterValue","value":"products_brand"},"scope":"global"},{"name":"operator","value":{"format":"StringParameterValue","value":"matches exactly"},"scope":"global"},{"name":"requestContextParameter","value":{"format":"StringParameterValue","value":"brand"},"scope":"global","startval":{},"schema":""},{"name":"required","value":{"format":"BooleanParameterValue","value":false},"scope":"global"},{"name":"queryPathParameter","value":{"format":"StringParameterValue","value":""},"scope":"global","startval":{},"schema":""},{"name":"orCondition","value":{"format":"BooleanParameterValue","value":false},"scope":"global"},{"name":"boostFilter","value":{"format":"BooleanParameterValue","value":false},"scope":"global"},{"name":"boostWeight","value":{"format":"StringParameterValue","value":"500"},"scope":"global","startval":{},"schema":""}],"segmentationIds":null,"segmentationUniqueKeys":[],"CPOInitiativeId":null,"notes":null,"options":{"status":null,"includeWidgets":null,"excludeWidgets":null,"allWidgets":null,"conditionalSegments":null,"conditionalProductSelections":null,"ordering":null,"parameters":[{"name":"system","values":["false"]}],"allLinkedAccounts":null,"accounts":null},"icons":{"strategy":{"value":"cpo_sales.png","tooltip":"SALES OPTIMIZATION"},"level":{"value":"L1","tooltip":"LEVEL 1 - ONLINE CONVERSIONS"},"initiative":{"value":"fa-folder","tooltip":"EFFECTIVE CONTEXT"},"character":{"value":"","tooltip":""},"mode":{"label":"","value":"","tooltip":""}},"sections":[{"id":"main","label":"Values","active":true},{"id":"advanced","label":"Advanced","active":false}],"status":false,"isSelected":true}]`

## Initial Setup
If you want to install the entire repository as available (for local/testing/demo environments), please check the [Initial Setup guidelines](https://github.com/boxalino/rtux-integration-magento2/wiki/Initial-Setup-(All-At-Once))