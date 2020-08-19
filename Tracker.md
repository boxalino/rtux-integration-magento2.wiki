In order to have meaningful real-time recommendations and relevant statistics for the reports, the API tracker **must** be enabled.
This is done the moment the [tracker template](https://github.com/boxalino/rtux-magento2/blob/master/view/frontend/templates/tracker.phtml) is added on the layout (as seen [in the default.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/layout/default.xml#L13))

The API narrative tracker is able to follow user-activity, to closely track what content the user is currently viewing and/or what has left an "impression" on the visitor.

This is ensured by the proper [markups used in the templates](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716641/JS+Tracker+API#Narrative-HTML-markup-requirements) that are rendering the API response, or are detached from our integration.

For more information or extended use-cases, please consult the [JS Tracker API documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716641/JS+Tracker+API)