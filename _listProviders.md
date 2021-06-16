# [API] listProviders

**action**:  display all providers present within Mylar.

**restrictions**: no restrictions due to no arguements.

**arguments allowed**: takes no arguements

**response Type**: json

**response Schema**:
```
{
 "$schema": "https://json-schema.org/draft/2020-12/schema",
 "title": "listProviders",
 "type": "object",
 "properties": {
   "success": {
     "type": "boolean",
     "description": "success status of API job."
   },
   "data: {
     "type": "object",
     "properties": {
       "newznabs": [
         {
           "name": {
             "type": "string",
             "description": "the name of the provider."
           },
           "host": {
             "type": "string",
             "description": "the API host url of the provider."
           },
           "apikey": {
             "type": "string",
             "description": "the API key for the specific provider."
           },
           "uid": {
             "type": ["string", null],
             "description": "the UID of the user for this provider. This is required for RSS in some cases."
           },
           "categories": {
             "type": ["string", null],
             "description": "the categories for the provider to use"
           },
           "enabled": {
             "type": ["boolean", null],
             "description": "provider will be enabled upon being added"
           },
           "disabled": {
             "type": ["boolean", null],
             "description": "provider will be disabled upon being added"
           }
         }
       ],
       "torznabs": [
         {
           "name": {
             "type": "string",
             "description": "the name of the provider."
           },
           "host": {
             "type": "string",
             "description": "the API host url of the provider."
           },
           "apikey": {
             "type": "string",
             "description": "the API key for the specific provider."
           },
           "categories": {
             "type": ["string", null],
             "description": "the categories for the provider to use"
           },
           "enabled": {
             "type": ["boolean", null],
             "description": "provider will be enabled upon being added"
           },
           "disabled": {
             "type": ["boolean", null],
             "description": "provider will be disabled upon being added"
           }
         }
       ]
     }
   }
 }
}
```
**example call**: `http://localhost:8090/api?cmd=seriesjsonListing&apikey=<apikey>`

**example response**:

```JSON
{
  "success": true,
  "data": {
    "newznabs": [
      {
        "name": "newznab site",
        "host": "https://newznab.host.address",
        "apikey": "newznab_site_apikey_here",
        "categories": null,
        "uid": "28191",
        "enabled": true,
      },
      {
        "name": "testingnewznab",
        "host": "https://testing.com",
        "apikey": "testingthiswitharandomkey",
        "categories": "#7030",
        "uid": "",
        "enabled": false,
       }
    ],
    "torznabs": [
      {
        "name": "torznab_site",
        "host": "http://yourhost:9117/api/v2.0/indexers/torznab_site/results/torznab/",
        "apikey": "random_api_key_here",
        "categories": "7000,100027",
        "enabled": true
      },
      {
        "name": "some tracker",
        "host": "http://yourhost:9117/api/v2.0/indexers/sometracker/results/torznab/", 
        "apikey": "random_api_key_here",
        "categories": "100055",
        "enabled": false
      }
    ],
 }
}
```

**example call**: `http://localhost:8090/api?cmd=listProviders&apikey=<apikey>`