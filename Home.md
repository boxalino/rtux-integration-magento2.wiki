Boxalino Narrative API is a REST API supporting a configurable JSON data structure as input and output.

The Boxalino Real Time User Experience (RTUX) Integration repository will consist of integration guidelines aiming to assist the integration teams assigned with the Boxalino project. It will provide code samples to the most commonly used default requests which covers the vast majority of cases for the typical Boxalino integration.

Before continuing, make sure that:
1. a narrative API endpoint has been provided for the Boxalino account 
2. the Boxalino account has an active data index (be it development or production)
3. the working setup is using the appropriate configurations (dev/test flags, API key, account name, etc)

The API can be directly called by following [the official **Narrative API Technical References**](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference)

## Before you start
Before any API call can be done, the following prerequisites have to be reviewed:

1. There is an available data index for the account. 
This can be done by:
   * [installing the data exporter](https://github.com/boxalino/exporter-magento2)
   * setting up the configurations in the Boxalino Exporter back-end tabs
   * [configure delta runs](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/crontab.xml) -- if needed
   * triggering a full export `php bin/magento indexer:reindex boxalino_exporter` 
2. Declare the [Response Registry](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L7) (used to store the API response and access it for further blocks & layout regions)
3. Declare the [Sorting interface](https://github.com/boxalino/rtux-integration-magento2/wiki/Sorting) 
4. [Activate the tracker](https://github.com/boxalino/rtux-integration-magento2/wiki/Tracker)

**Check [the 1.0.0.1 tag](https://github.com/boxalino/rtux-integration-magento2/tree/1.0.0.1) where all the steps are included.**