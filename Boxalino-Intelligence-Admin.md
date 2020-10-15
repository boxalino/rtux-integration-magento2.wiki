The Boxalino Intelligence Admin is the control panel for optimization and integration aspects.
In order to access it, please log in by accessing the [Boxalino Intelligence page](https://intelligence.bx-cloud.com/#)

### TPO
In order to create a narrative or define a context, a TPO must exist with the given name (ex: search, navigation, related, home, etc)


### Layout Blocks
The Layout Blocks (aslo known as _visual elements_) are located in the [Marketing >> Layout Block menu](https://intelligence.bx-cloud.com/#/app/visual-elements)

As an integrator, there are 2 ways of creating layout block:
1. The **green button "+ Add"** on top-left 
2. The **grey button "Import"** on bottom-left. The imported content must be **JSON**.

For any integration use-case, [sample JSON elements are provided](https://github.com/boxalino/rtux-integration-magento2/wiki/JSON-Guidelines-(Complete)#marketing--layout-block) which can be imported once the namespace for templates/blocks/models has been updated.

### Narratives
The Narratives layouts are located in the [Marketing >> Narratives menu](https://intelligence.bx-cloud.com/#/app/narratives)

As an integrator, there are 2 ways of creating the narrative:
1. The **green button "+ Add"** on top-left 
2. The **grey button "Import"** on bottom-left. The imported content must be **JSON**.

For any integration use-case, [sample JSON narratives layouts are provided](https://github.com/boxalino/rtux-integration-magento2/wiki/JSON-Guidelines-(Complete)#marketing--narratives) which can be imported as they are.

The Layout Blocks are used in order to create your narrative layout.

### Template Resources
Template resources are used in order to access dynamic content.
These are generally provided by your Boxalino team, unless instructed otherwise.

Check [Advanced >> Template Resources](https://intelligence.bx-cloud.com/#/app/template-resources) to see the available resources for you.

Ex: for the search strategy, [the **some_results** and **sub_phrases**](https://intelligence.bx-cloud.com/#/app/template-resources) elements have to be imported. They are used for the _search conditional layout_ to check if the API request has some results, sub-phrases or noresults context.

### Deploy
In order for the content to be available on the API request with `**"test":true**` - please click on the button "Test" on the views.

In order for the content to be part of the API response for the `**"test":false**` - please go to [Deployment >> Publishing](https://intelligence.bx-cloud.com/#/app/publishing) and click on **"Publish All"**

