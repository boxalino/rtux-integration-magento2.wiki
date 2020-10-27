### Upon agreement, our team can _assist_ a full-feature deploy setup for your integration process kick-off.

When your own integration repository has been created, please share the **namespace** in order for your Boxalino contact to load the Layout Blocks and set the default narrative layouts in the account. Reach out on Slack whenever this is done.

### Prerequisites
The dependencies have to be added to your project (based on the tags/branchs declared dependencies):

* `composer require boxalino/rtux-magento2` (add version if restricted environment)
* `composer require boxalino/exporter-magento` (add version if restricted environment)
* `php bin/magento module:enable Boxalino_RealTimeUserExperience Boxalino_Exporter`
*  Configure the plugins (exporter & framework) with the provided credentials. [More Info](https://github.com/boxalino/rtux-magento2/wiki/Configurations)

### Setup
1. Copy (not clone) [the integration repository](https://github.com/boxalino/rtux-integration-magento2/) in **your own private repository/project codebase**

**The full integration codebase must be copied ONLY if a full-feature test is desired. Otherwise, use the [tag 1.0.0.1](https://github.com/boxalino/rtux-integration-magento2/tree/1.0.0.1) as base.**

2. Change the namespace by:
    * update your project`s the composer.json dependencies and psr-4 declaration as seen on [composer.json](https://github.com/boxalino/rtux-integration-magento2/blob/master/composer.json)
    * update/replace the [registration.php](https://github.com/boxalino/rtux-integration-magento2/blob/master/registration.php)
    * replacing the **BoxalinoClientProject\BoxalinoIntegration** with your own project namespace
    * replacing the **BoxalinoClientProject_BoxalinoIntegration** with your own project namespace

3. **Communicate your project namespace** back to Boxalino. We will load the [_elements JSON_](https://github.com/boxalino/rtux-integration-magento2/wiki/JSON-Guidelines-(Complete)) and load the default narrative layouts in your account (step 4 in the [Integration Setup](https://github.com/boxalino/rtux-integration-magento2#setup-for-localtesting-purposes))

4. Activate the plugins (Magento2 way)
    * your plugin activation

5. Generic Magento2 deployment events (flush cache / run setup:upgrade / setup:di:compile depending on your environment/ re-compile the theme)

6. Set plugin configurations (for framework and exporter)
    * set the exporter configuration per websites 
    * disable the plugins (framework and exporter) where it is not in use. 
    * more information available on [Configurations wiki](https://github.com/boxalino/rtux-magento2/wiki/Configurations)

7. Run the exporter to kick-off the data index 
    * `php bin/magento indexer:reindex boxalino_exporter`

8. The navigation, search, autocomplete will be replaced immediately

For more details (sorting, facets, etc) please check the available documentation.

**The provided JSON samples for the Narrative layout and the Layout blocks are found in [Boxalino Intelligence Admin](https://github.com/boxalino/rtux-integration-magento2/wiki/Boxalino-Intelligence-Admin)**
