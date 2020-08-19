Boxalino Narrative API is a REST API supporting a configurable JSON data structure as input and output.

The Boxalino Real Time User Experience (RTUX) Integration repository will consist of integration guidelines aiming to assist the integration teams assigned with the Boxalino project. It will provide code samples to the most commonly used default requests which covers the vast majority of cases for the typical Boxalino integration.

Before continuing, make sure that:
1. a narrative API endpoint has been provided for the Boxalino account 
2. the Boxalino account has an active data index (be it development or production)
3. the working setup is using the appropriate configurations (dev/test flags, API key, account name, etc)

Per request, the official **Narrative API Technical References** can be provided.

## Before you start
Before any API call can be done, the following dependencies have to be declared:

1. [Install the data exporter](https://github.com/boxalino/exporter-magento2), [configure](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/crontab.xml) and do a full export
2. [Enable the tracker](https://github.com/boxalino/rtux-integration-magento2/wiki/Tracker)
3. Declare the [Response Registry](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L7)
4. Declare the [Sorting model](https://github.com/boxalino/rtux-integration-magento2/wiki/Sorting)