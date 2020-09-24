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

## Marketing >> Layout Block
These are the layout blocks for a default setup:

`[
  {
    "id": 970,
    "uniqueKey": "autocomplete_suggestion_list",
    "parametersJsonScheme": "{\n  \"title\": \"Autocomplete Text List\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"ac-queries accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-acQueries",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "template",
        "values": [
          "#rtux-suggestion-template"
        ]
      },
      {
        "name": "content",
        "values": [
          "suggestion"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 972,
    "uniqueKey": "product_list_api",
    "parametersJsonScheme": "{\n  \"title\": \"Product List\",\n  \"type\": \"object\",\n  \"properties\": {\n     \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hits",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/listing.phtml"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ListProduct"
        ]
      },
      {
        "name": "model",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiEntityCollection"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_product_list"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 973,
    "uniqueKey": "search_title_api",
    "parametersJsonScheme": "{\n  \"title\": \"Title (H1)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Normal Search Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"normal search titlein German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"normal search title in English\"\n        }\n      }\n    },\n    \"bx_alternate_title\": {\n      \"type\": \"object\",\n      \"title\": \"Corrected Search Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"corrected search title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"corrected search titlein English\"\n        }\n      }\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-search-title",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Api\\Block"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/element/title-h1.phtml"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_search_title"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 974,
    "uniqueKey": "autocomplete_suggestion",
    "parametersJsonScheme": "{\n  \"title\": \"Autocomplete Suggestion\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"autocomplete accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-acQuery",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "class",
        "values": [
          "suggestion-item sub_product_suggestions sub_id_"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 976,
    "uniqueKey": "product",
    "parametersJsonScheme": "{\n  \"title\": \"Product\",\n  \"type\": \"object\",\n  \"properties\": {\n \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/list/item.phtml"
        ]
      },
      {
        "name": "bx-hit",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_product_item"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Item\\Block"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 977,
    "uniqueKey": "pagination",
    "parametersJsonScheme": "{\n  \"title\": \"Pager Parameters (per Magento2 configurations)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"useContainer\": {\n      \"title\": \"Use container\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"showAmounts\": {\n      \"title\": \"Show amounts\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"showPerPage\": {\n      \"title\": \"Show per page\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    },\n    \"showPager\": {\n      \"title\": \"Show pager\",\n      \"type\": \"boolean\",\n      \"format\": \"checkbox\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-pagination",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_pagination"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Pager"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/list/toolbar/pagination.phtml"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 978,
    "uniqueKey": "sorting",
    "parametersJsonScheme": "{\n  \"title\": \"Sorting\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-sort",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_sorting"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Sorting"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/list/toolbar/sorter.phtml"
        ]
      },
      {
        "name": "model",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiSorting"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 979,
    "uniqueKey": "toolbar",
    "parametersJsonScheme": "{\n  \"title\": \"Accessor\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hitCounts",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_toolbar"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Toolbar"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/list/toolbar.phtml"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 980,
    "uniqueKey": "title_h3",
    "parametersJsonScheme": "{\n  \"title\": \"Title (H3)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"title in English\"\n        }\n      }\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/element/title-h3.phtml"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_title_h3"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Api\\Block"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 981,
    "uniqueKey": "title_h1",
    "parametersJsonScheme": "{\n  \"title\": \"Title (H1)\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Title\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"title in English\"\n        }\n      }\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_title_h1"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Api\\Block"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/element/title-h1.phtml"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 982,
    "uniqueKey": "title_h3_see_all_link",
    "parametersJsonScheme": "{\n  \"title\": \"Title (h3) with 'See All' link\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"Title in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"Title in English\"\n        }\n      }\n    },\n    \"see_all_label\": {\n      \"type\": \"object\",\n      \"title\": \"See all link label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"See all link label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"See all link label in English\"\n        }\n      }\n    },\n    \"see_all_link\": {\n      \"type\": \"object\",\n      \"title\": \"See all link\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"See all link in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"See all link in English\"\n        }\n      }\n    },\n   \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_title_h3_see_all_link"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Api\\Block"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/element/title-h3-see-all-link.phtml"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 983,
    "uniqueKey": "pdp_recommendation_ids",
    "parametersJsonScheme": "{\n  \"title\": \"Product List\",\n  \"type\": \"object\",\n  \"properties\": {\n     \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    },\n \"type\": {\n      \"type\": \"string\",\n      \"description\": \"Recommendation block type (related, upsell, etc)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hits",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "model",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiEntityCollection"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_pdp_ids"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 984,
    "uniqueKey": "toolbar_pagination",
    "parametersJsonScheme": "{\n  \"title\": \"Accessor\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hitCounts",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_toolbar_pagination"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Toolbar"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/list/toolbar.phtml"
        ]
      }
    ],
    "subRenderings": [
      {
        "parameters": [],
        "rendering": {
          "contexts": [],
          "layoutModels": [],
          "visualElements": [
            {
              "visualElementModelUniqueKey": "pagination",
              "label": null,
              "parameters": [
                {
                  "name": "useContainer",
                  "values": [
                    "true"
                  ]
                },
                {
                  "name": "showAmounts",
                  "values": [
                    "false"
                  ]
                },
                {
                  "name": "showPerPage",
                  "values": [
                    "true"
                  ]
                },
                {
                  "name": "showPager",
                  "values": [
                    "true"
                  ]
                }
              ],
              "visualElement": null,
              "subRenderings": []
            }
          ],
          "parameters": null
        }
      }
    ],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 985,
    "uniqueKey": "toolbar_sort_options",
    "parametersJsonScheme": "{\n  \"title\": \"Accessor\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hitCounts",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_toolbar_sorting"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Toolbar"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/catalog/product/list/toolbar.phtml"
        ]
      }
    ],
    "subRenderings": [
      {
        "parameters": [],
        "rendering": {
          "contexts": [],
          "layoutModels": [],
          "visualElements": [
            {
              "visualElementModelUniqueKey": "sorting",
              "label": null,
              "parameters": [],
              "visualElement": null,
              "subRenderings": []
            }
          ],
          "parameters": null
        }
      }
    ],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 986,
    "uniqueKey": "facet_top_api",
    "parametersJsonScheme": "{\n  \"title\": \"Top Facet\",\n  \"type\": \"object\",\n  \"properties\": {\n  \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-facets",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "name",
        "values": [
          "catalog.navigation.top"
        ]
      },
      {
        "name": "position",
        "values": [
          "top"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\LayeredNavigation\\Layer\\Navigation"
        ]
      },
      {
        "name": "model",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiFacet"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/layered-navigation/top.phtml"
        ]
      },
      {
        "name": "child",
        "values": [
          "renderer-top"
        ]
      }
    ],
    "subRenderings": [
      {
        "parameters": [],
        "rendering": {
          "contexts": [],
          "layoutModels": [],
          "visualElements": [
            {
              "visualElementModelUniqueKey": "facet_renderer_api",
              "label": null,
              "parameters": [
                {
                  "name": "name",
                  "values": [
                    "renderer-top"
                  ]
                },
                {
                  "name": "accessor",
                  "values": []
                }
              ],
              "visualElement": null,
              "subRenderings": []
            }
          ],
          "parameters": null
        }
      }
    ],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 987,
    "uniqueKey": "facet_renderer_api",
    "parametersJsonScheme": "{\n  \"title\": \"Facets Renderer (filter view)\",\n  \"type\": \"object\",\n  \"properties\": {\n  \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "name",
        "values": [
          "renderer"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\LayeredNavigation\\Layer\\Filter"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/layered-navigation/layer/filter.phtml"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 988,
    "uniqueKey": "facet_state_api",
    "parametersJsonScheme": "{\n  \"title\": \"Facets State (active filters)\",\n  \"type\": \"object\",\n  \"properties\": {\n  \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "name",
        "values": [
          "state"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\LayeredNavigation\\Layer\\State"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/layered-navigation/layer/state.phtml"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 989,
    "uniqueKey": "facet_navigation_api",
    "parametersJsonScheme": "{\n  \"title\": \"Navigation Facets\",\n  \"type\": \"object\",\n  \"properties\": {\n  \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"facet accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-facets",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoRealTimeUserExperienceIntegration::api/layered-navigation/navigation.phtml"
        ]
      },
      {
        "name": "name",
        "values": [
          "catalog.navigation.left"
        ]
      },
      {
        "name": "position",
        "values": [
          "left"
        ]
      },
      {
        "name": "model",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiFacet"
        ]
      },
      {
        "name": "type",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\LayeredNavigation\\Layer\\Navigation"
        ]
      },
      {
        "name": "child",
        "values": [
          "state",
          "state",
          "renderer"
        ]
      }
    ],
    "subRenderings": [
      {
        "parameters": [],
        "rendering": {
          "contexts": [],
          "layoutModels": [],
          "visualElements": [
            {
              "visualElementModelUniqueKey": "facet_state_api",
              "label": null,
              "parameters": [
                {
                  "name": "accessor",
                  "values": [
                    ""
                  ]
                }
              ],
              "visualElement": null,
              "subRenderings": []
            },
            {
              "visualElementModelUniqueKey": "facet_renderer_api",
              "label": null,
              "parameters": [
                {
                  "name": "accessor",
                  "values": [
                    ""
                  ]
                }
              ],
              "visualElement": null,
              "subRenderings": []
            }
          ],
          "parameters": null
        }
      }
    ],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 998,
    "uniqueKey": "autocomplete_hit_list",
    "parametersJsonScheme": "{\n  \"title\": \"Hits List\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"title\": {\n      \"type\": \"object\",\n      \"title\": \"Label\",\n      \"properties\": {\n        \"de\": {\n          \"type\": \"string\",\n          \"description\": \"label in German\"\n        },\n        \"en\": {\n          \"type\": \"string\",\n          \"description\": \"label in English\"\n        }\n      }\n    },\n \"content\": {\n      \"type\": \"string\",\n      \"description\": \"hits content (blog, product, etc)\"\n    },\n \"template\": {\n      \"type\": \"string\",\n      \"description\": \"hits template (JS id as configured)\"\n    },\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hits",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 999,
    "uniqueKey": "autocomplete_hit",
    "parametersJsonScheme": "{\n  \"title\": \"Autocomplete Product\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "bx-hit",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "content-resource",
        "values": [
          "c-r=t"
        ]
      },
      {
        "name": "class",
        "values": [
          "suggestion-item global_product_suggestions"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  }
]`


## Marketing >> Narratives
`[
  {
    "id": 882,
    "status": null,
    "uniqueKey": "home",
    "aliases": null,
    "widgets": [
      "home"
    ],
    "allWidgets": null,
    "parametersJsonScheme": null,
    "seoContent": {
      "title": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "metaTags": [],
      "h1": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "others": [
        {
          "name": "breadcrumbs",
          "value": [
            {
              "language": "de",
              "value": ""
            }
          ]
        }
      ]
    },
    "contexts": [],
    "layoutModels": null,
    "acts": [
      {
        "parameters": [
          null
        ],
        "chapter": {
          "format": "CPOActChapter",
          "contexts": [],
          "subActs": [],
          "journeyStepUniqueKeys": null,
          "callToActions": null,
          "renderings": [
            {
              "parameters": [
                null
              ],
              "rendering": {
                "contexts": [],
                "layoutModels": [],
                "visualElements": [
                  {
                    "visualElementModelUniqueKey": "title_h3",
                    "label": "Recommendation Title",
                    "parameters": [
                      {
                        "name": "title",
                        "values": [
                          "{\"de\":\"Ihre persöhnliche Empfehlungen\",\"en\":\"Our recommendations for you\"}"
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [],
                          "parameters": null
                        }
                      }
                    ]
                  },
                  {
                    "visualElementModelUniqueKey": "product_list_api",
                    "label": "Product List",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "product",
                              "label": "Dynamic Product",
                              "parameters": [
                                {
                                  "name": "accessor",
                                  "values": [
                                    ""
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  }
                ],
                "parameters": null
              }
            }
          ],
          "parameters": null
        }
      }
    ],
    "parameters": [],
    "route": "narratives",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 883,
    "status": null,
    "uniqueKey": "search",
    "aliases": null,
    "widgets": [
      "search"
    ],
    "allWidgets": null,
    "parametersJsonScheme": null,
    "seoContent": {
      "title": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "metaTags": [],
      "h1": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "others": [
        {
          "name": "breadcrumbs",
          "value": [
            {
              "language": "de",
              "value": ""
            }
          ]
        }
      ]
    },
    "contexts": [],
    "layoutModels": null,
    "acts": [
      {
        "parameters": [
          null
        ],
        "chapter": {
          "format": "CPOActBranching",
          "contexts": [
            {
              "choiceIds": [],
              "journeySteps": [],
              "variantIds": [],
              "excludedUseCaseIds": [],
              "languages": [],
              "queryTexts": [],
              "emptyQuery": null,
              "fromIndex": null,
              "toIndex": null,
              "contextItems": [],
              "contextParameters": [],
              "orContextParameters": null,
              "checkOtherContextParametersNotSetExclusive": null,
              "checkOtherContextParametersNotSetList": [],
              "filters": [],
              "orFilters": null,
              "checkOtherFiltersNotSetExclusive": null,
              "checkOtherFiltersNotSetList": [],
              "segmentationUniqueKeys": [],
              "scriptConditions": [
                {
                  "expression": "{{template-some_results}}",
                  "operator": "",
                  "values": [],
                  "orCondition": false
                }
              ],
              "orScriptConditions": false
            }
          ],
          "subActs": [
            {
              "parameters": [
                null
              ],
              "act": {
                "format": "CPOActChapter",
                "contexts": [],
                "subActs": [],
                "journeyStepUniqueKeys": null,
                "callToActions": null,
                "renderings": [
                  {
                    "parameters": [
                      null
                    ],
                    "rendering": {
                      "contexts": [],
                      "layoutModels": [],
                      "visualElements": [
                        {
                          "visualElementModelUniqueKey": "facet_navigation_api",
                          "label": "Facets (left)",
                          "parameters": [
                            {
                              "name": "accessor",
                              "values": [
                                ""
                              ]
                            }
                          ],
                          "visualElement": null,
                          "subRenderings": [
                            {
                              "parameters": [
                                null
                              ],
                              "rendering": {
                                "contexts": [],
                                "layoutModels": [],
                                "visualElements": [],
                                "parameters": null
                              }
                            }
                          ]
                        },
                        {
                          "visualElementModelUniqueKey": "facet_top_api",
                          "label": "Top facets",
                          "parameters": [
                            {
                              "name": "accessor",
                              "values": [
                                ""
                              ]
                            }
                          ],
                          "visualElement": null,
                          "subRenderings": [
                            {
                              "parameters": null,
                              "rendering": {
                                "contexts": [],
                                "layoutModels": [],
                                "visualElements": [],
                                "parameters": null
                              }
                            }
                          ]
                        },
                        {
                          "visualElementModelUniqueKey": "search_title_api",
                          "label": "Search Title",
                          "parameters": [
                            {
                              "name": "title",
                              "values": [
                                "{\"de\":\"Suchergebnisse für '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.requests[0].searchQuery^'\"}"
                              ]
                            },
                            {
                              "name": "bx_alternate_title",
                              "values": [
                                "{\"de\":\"Korrigierte suchergebnisse für '$.responses[0].correctedSearchQuery^' statt '$.requests[0].searchQuery^'\",\"en\":\"Search results for '$.responses[0].correctedSearchQuery^' instead of '$.requests[0].searchQuery^'\"}"
                              ]
                            },
                            {
                              "name": "accessor",
                              "values": [
                                ""
                              ]
                            }
                          ],
                          "visualElement": null,
                          "subRenderings": [
                            {
                              "parameters": [
                                null
                              ],
                              "rendering": {
                                "contexts": [],
                                "layoutModels": [],
                                "visualElements": [],
                                "parameters": null
                              }
                            }
                          ]
                        },
                        {
                          "visualElementModelUniqueKey": "toolbar_sort_options",
                          "label": "Toolber with sorting options",
                          "parameters": [
                            {
                              "name": "accessor",
                              "values": [
                                ""
                              ]
                            }
                          ],
                          "visualElement": null,
                          "subRenderings": [
                            {
                              "parameters": [
                                null
                              ],
                              "rendering": {
                                "contexts": [],
                                "layoutModels": [],
                                "visualElements": [],
                                "parameters": null
                              }
                            }
                          ]
                        },
                        {
                          "visualElementModelUniqueKey": "product_list_api",
                          "label": "Product List",
                          "parameters": [
                            {
                              "name": "accessor",
                              "values": [
                                ""
                              ]
                            }
                          ],
                          "visualElement": null,
                          "subRenderings": [
                            {
                              "parameters": [
                                null
                              ],
                              "rendering": {
                                "contexts": [],
                                "layoutModels": [],
                                "visualElements": [
                                  {
                                    "visualElementModelUniqueKey": "product",
                                    "label": null,
                                    "parameters": [
                                      {
                                        "name": "accessor",
                                        "values": [
                                          ""
                                        ]
                                      }
                                    ],
                                    "visualElement": null,
                                    "subRenderings": [
                                      {
                                        "parameters": [
                                          null
                                        ],
                                        "rendering": {
                                          "contexts": [],
                                          "layoutModels": [],
                                          "visualElements": [],
                                          "parameters": null
                                        }
                                      }
                                    ]
                                  }
                                ],
                                "parameters": null
                              }
                            }
                          ]
                        },
                        {
                          "visualElementModelUniqueKey": "toolbar_pagination",
                          "label": "Toolbar with pagination",
                          "parameters": [
                            {
                              "name": "accessor",
                              "values": [
                                ""
                              ]
                            }
                          ],
                          "visualElement": null,
                          "subRenderings": [
                            {
                              "parameters": [
                                null
                              ],
                              "rendering": {
                                "contexts": [],
                                "layoutModels": [],
                                "visualElements": [],
                                "parameters": null
                              }
                            }
                          ]
                        }
                      ],
                      "parameters": null
                    }
                  }
                ],
                "parameters": null
              }
            },
            {
              "parameters": null,
              "act": {
                "format": "CPOActBranching",
                "contexts": [
                  {
                    "choiceIds": [],
                    "journeySteps": [],
                    "variantIds": [],
                    "excludedUseCaseIds": [],
                    "languages": [],
                    "queryTexts": [],
                    "emptyQuery": null,
                    "fromIndex": null,
                    "toIndex": null,
                    "contextItems": [],
                    "contextParameters": [],
                    "orContextParameters": null,
                    "checkOtherContextParametersNotSetExclusive": null,
                    "checkOtherContextParametersNotSetList": [],
                    "filters": [],
                    "orFilters": null,
                    "checkOtherFiltersNotSetExclusive": null,
                    "checkOtherFiltersNotSetList": [],
                    "segmentationUniqueKeys": [],
                    "scriptConditions": [
                      {
                        "expression": "{{template-sub_phrases}}",
                        "operator": "",
                        "values": [],
                        "orCondition": false
                      }
                    ],
                    "orScriptConditions": false
                  }
                ],
                "subActs": [
                  {
                    "parameters": [
                      null
                    ],
                    "act": {
                      "format": "CPOActChapter",
                      "contexts": [],
                      "subActs": [],
                      "journeyStepUniqueKeys": null,
                      "callToActions": null,
                      "renderings": [
                        {
                          "parameters": [
                            null
                          ],
                          "rendering": {
                            "contexts": [],
                            "layoutModels": [],
                            "visualElements": [
                              {
                                "visualElementModelUniqueKey": "title_h1",
                                "label": "Subphrases title",
                                "parameters": [
                                  {
                                    "name": "title",
                                    "values": [
                                      "{\"de\":\"Keine Ergebnisse für alle Ihre Such Wörter für '$.requests[0].searchQuery^', aber hier sind Teil Ergebnisse\",\"en\":\"No results matching  '$.requests[0].searchQuery^', but here are part of the results\"}"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "product_list_api",
                                "label": "Subphrases products",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      ""
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [
                                        {
                                          "visualElementModelUniqueKey": "title_h3_see_all_link",
                                          "label": "See all for the subphrase",
                                          "parameters": [
                                            {
                                              "name": "title",
                                              "values": [
                                                "{\"de\":\"{{sub-phrases-queryText}}\",\"en\":\"{{sub-phrases-queryText}}\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_label",
                                              "values": [
                                                "{\"de\":\"sehe alle\",\"en\":\"see all\"}"
                                              ]
                                            },
                                            {
                                              "name": "see_all_link",
                                              "values": [
                                                "{\"de\":\"?q={{sub-phrases-queryText}}\",\"en\":\"?q={{sub-phrases-queryText}}\"}"
                                              ]
                                            },
                                            {
                                              "name": "accessor",
                                              "values": [
                                                "sub-phrases-{{#iterate-sub-phrases-queryText}}{{iterate-sub-phrases-queryText}}{{/iterate-sub-phrases-queryText}}"
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        },
                                        {
                                          "visualElementModelUniqueKey": "product",
                                          "label": null,
                                          "parameters": [
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        }
                                      ],
                                      "parameters": null
                                    }
                                  }
                                ]
                              }
                            ],
                            "parameters": null
                          }
                        }
                      ],
                      "parameters": null
                    }
                  },
                  {
                    "parameters": null,
                    "act": {
                      "format": "CPOActChapter",
                      "contexts": [],
                      "subActs": [],
                      "journeyStepUniqueKeys": null,
                      "callToActions": null,
                      "renderings": [
                        {
                          "parameters": [
                            null
                          ],
                          "rendering": {
                            "contexts": [],
                            "layoutModels": [],
                            "visualElements": [
                              {
                                "visualElementModelUniqueKey": "title_h1",
                                "label": "No results title",
                                "parameters": [
                                  {
                                    "name": "title",
                                    "values": [
                                      "{\"de\":\"Leider haben wir für '$.requests[0].searchQuery^' nichts gefunden.\",\"en\":\"We are sorry, there are no products for '$.requests[0].searchQuery^'\"}"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "title_h3",
                                "label": "Product suggestion title",
                                "parameters": [
                                  {
                                    "name": "title",
                                    "values": [
                                      "{\"de\":\"Das könnte dir auch gefallen\",\"en\":\"You might like\"}"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [],
                                      "parameters": null
                                    }
                                  }
                                ]
                              },
                              {
                                "visualElementModelUniqueKey": "product_list_api",
                                "label": "No results products",
                                "parameters": [
                                  {
                                    "name": "accessor",
                                    "values": [
                                      "noresults"
                                    ]
                                  }
                                ],
                                "visualElement": null,
                                "subRenderings": [
                                  {
                                    "parameters": [
                                      null
                                    ],
                                    "rendering": {
                                      "contexts": [],
                                      "layoutModels": [],
                                      "visualElements": [
                                        {
                                          "visualElementModelUniqueKey": "product",
                                          "label": "Dynamic product",
                                          "parameters": [
                                            {
                                              "name": "accessor",
                                              "values": [
                                                ""
                                              ]
                                            }
                                          ],
                                          "visualElement": null,
                                          "subRenderings": [
                                            {
                                              "parameters": [
                                                null
                                              ],
                                              "rendering": {
                                                "contexts": [],
                                                "layoutModels": [],
                                                "visualElements": [],
                                                "parameters": null
                                              }
                                            }
                                          ]
                                        }
                                      ],
                                      "parameters": null
                                    }
                                  }
                                ]
                              }
                            ],
                            "parameters": null
                          }
                        }
                      ],
                      "parameters": null
                    }
                  }
                ],
                "indexesTrue": [
                  0
                ],
                "indexesFalse": [
                  1
                ]
              }
            }
          ],
          "indexesTrue": [
            0
          ],
          "indexesFalse": [
            1
          ]
        }
      }
    ],
    "parameters": [],
    "route": "narratives",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 884,
    "status": null,
    "uniqueKey": "navigation",
    "aliases": null,
    "widgets": [
      "navigation"
    ],
    "allWidgets": null,
    "parametersJsonScheme": null,
    "seoContent": {
      "title": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "metaTags": [],
      "h1": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "others": [
        {
          "name": "breadcrumbs",
          "value": [
            {
              "language": "de",
              "value": ""
            }
          ]
        }
      ]
    },
    "contexts": [],
    "layoutModels": null,
    "acts": [
      {
        "parameters": [
          null
        ],
        "chapter": {
          "format": "CPOActChapter",
          "contexts": [],
          "subActs": [],
          "journeyStepUniqueKeys": null,
          "callToActions": null,
          "renderings": [
            {
              "parameters": [
                null
              ],
              "rendering": {
                "contexts": [],
                "layoutModels": [],
                "visualElements": [
                  {
                    "visualElementModelUniqueKey": "facet_navigation_api",
                    "label": "Left facets (navigation)",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [],
                          "parameters": null
                        }
                      }
                    ]
                  },
                  {
                    "visualElementModelUniqueKey": "toolbar_sort_options",
                    "label": "Toolbar with sorting",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [],
                          "parameters": null
                        }
                      }
                    ]
                  },
                  {
                    "visualElementModelUniqueKey": "product_list_api",
                    "label": "Category product list",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "product",
                              "label": null,
                              "parameters": [
                                {
                                  "name": "accessor",
                                  "values": [
                                    ""
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  },
                  {
                    "visualElementModelUniqueKey": "toolbar",
                    "label": "Bottom toolbar (pagination)",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "pagination",
                              "label": "Pagination",
                              "parameters": [
                                {
                                  "name": "useContainer",
                                  "values": [
                                    "true"
                                  ]
                                },
                                {
                                  "name": "showAmounts",
                                  "values": [
                                    "false"
                                  ]
                                },
                                {
                                  "name": "showPerPage",
                                  "values": [
                                    "false"
                                  ]
                                },
                                {
                                  "name": "showPager",
                                  "values": [
                                    "true"
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  }
                ],
                "parameters": null
              }
            }
          ],
          "parameters": null
        }
      }
    ],
    "parameters": [],
    "route": "narratives",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 885,
    "status": null,
    "uniqueKey": "pdp",
    "aliases": null,
    "widgets": [
      "related"
    ],
    "allWidgets": null,
    "parametersJsonScheme": null,
    "seoContent": {
      "title": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "metaTags": [],
      "h1": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "others": [
        {
          "name": "breadcrumbs",
          "value": [
            {
              "language": "de",
              "value": ""
            }
          ]
        }
      ]
    },
    "contexts": [],
    "layoutModels": null,
    "acts": [
      {
        "parameters": [
          null
        ],
        "chapter": {
          "format": "CPOActChapter",
          "contexts": [],
          "subActs": [],
          "journeyStepUniqueKeys": null,
          "callToActions": null,
          "renderings": [
            {
              "parameters": [
                null
              ],
              "rendering": {
                "contexts": [],
                "layoutModels": [],
                "visualElements": [
                  {
                    "visualElementModelUniqueKey": "pdp_recommendation_ids",
                    "label": "Related",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      },
                      {
                        "name": "type",
                        "values": [
                          "related"
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "product",
                              "label": null,
                              "parameters": [
                                {
                                  "name": "accessor",
                                  "values": [
                                    ""
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  },
                  {
                    "visualElementModelUniqueKey": "pdp_recommendation_ids",
                    "label": "Similar",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          "similar"
                        ]
                      },
                      {
                        "name": "type",
                        "values": [
                          "upsell"
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "product",
                              "label": null,
                              "parameters": [
                                {
                                  "name": "accessor",
                                  "values": [
                                    ""
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  }
                ],
                "parameters": null
              }
            }
          ],
          "parameters": null
        }
      }
    ],
    "parameters": [],
    "route": "narratives",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  },
  {
    "id": 886,
    "status": null,
    "uniqueKey": "autocomplete-js",
    "aliases": null,
    "widgets": [
      "autocomplete"
    ],
    "allWidgets": null,
    "parametersJsonScheme": null,
    "seoContent": {
      "title": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "metaTags": [],
      "h1": [
        {
          "language": "de",
          "value": ""
        }
      ],
      "others": [
        {
          "name": "breadcrumbs",
          "value": [
            {
              "language": "de",
              "value": ""
            }
          ]
        }
      ]
    },
    "contexts": [],
    "layoutModels": null,
    "acts": [
      {
        "parameters": [
          null
        ],
        "chapter": {
          "format": "CPOActChapter",
          "contexts": [],
          "subActs": [],
          "journeyStepUniqueKeys": null,
          "callToActions": null,
          "renderings": [
            {
              "parameters": [
                null
              ],
              "rendering": {
                "contexts": [],
                "layoutModels": [],
                "visualElements": [
                  {
                    "visualElementModelUniqueKey": "autocomplete_suggestion_list",
                    "label": "Suggestion list",
                    "parameters": [
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "autocomplete_suggestion",
                              "label": "Suggestion",
                              "parameters": [
                                {
                                  "name": "accessor",
                                  "values": [
                                    ""
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  },
                  {
                    "visualElementModelUniqueKey": "autocomplete_hit_list",
                    "label": "Product list",
                    "parameters": [
                      {
                        "name": "title",
                        "values": [
                          "{\"de\":\"Produkte\",\"en\":\"Products\"}"
                        ]
                      },
                      {
                        "name": "content",
                        "values": [
                          "product"
                        ]
                      },
                      {
                        "name": "accessor",
                        "values": [
                          ""
                        ]
                      },
                      {
                        "name": "template",
                        "values": [
                          "#rtux-product-template"
                        ]
                      }
                    ],
                    "visualElement": null,
                    "subRenderings": [
                      {
                        "parameters": [
                          null
                        ],
                        "rendering": {
                          "contexts": [],
                          "layoutModels": [],
                          "visualElements": [
                            {
                              "visualElementModelUniqueKey": "autocomplete_hit",
                              "label": "Dynamic Product",
                              "parameters": [
                                {
                                  "name": "accessor",
                                  "values": [
                                    ""
                                  ]
                                }
                              ],
                              "visualElement": null,
                              "subRenderings": [
                                {
                                  "parameters": [
                                    null
                                  ],
                                  "rendering": {
                                    "contexts": [],
                                    "layoutModels": [],
                                    "visualElements": [],
                                    "parameters": null
                                  }
                                }
                              ]
                            }
                          ],
                          "parameters": null
                        }
                      }
                    ]
                  }
                ],
                "parameters": null
              }
            }
          ],
          "parameters": null
        }
      }
    ],
    "parameters": [],
    "route": "narratives",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  }
]`