If you want to use this repository as is, the following elements can be imported in your Boxalino Intelligence Administration view.

## Advanced >> Template Resources
The below samples will add the logic for the 3-strategies search:

`[
  {
    "id": 407,
    "uniqueKey": "some_results",
    "status": "active",
    "accessor": "hits-",
    "parameterValue": {
      "value": "_count",
      "operator": ">",
      "condtionalValue": "0",
      "parameters": null
    },
    "conditional": null,
    "simple": null,
    "ifResources": [],
    "elseResources": [],
    "afterResources": [],
    "elseText": null,
    "parameterValues": [],
    "parameters": [],
    "route": "template-resources",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 408,
    "uniqueKey": "sub_phrases",
    "status": "active",
    "accessor": "facet-value-",
    "parameterValue": {
      "value": null,
      "operator": null,
      "condtionalValue": null,
      "parameters": null
    },
    "conditional": null,
    "simple": null,
    "ifResources": [],
    "elseResources": [],
    "afterResources": [],
    "elseText": null,
    "parameterValues": [],
    "parameters": [],
    "route": "template-resources",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  }
]`

