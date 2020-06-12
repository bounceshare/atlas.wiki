## Sample Config

Here is a sample json. Fields behave in accordance to their names. Somethings to note are - 
* You can add a page at root or within a tab. Have a look at the Covid19 section of the json in the example below.
* You can either make the page hit a remote api(Eg. Demo) to fetch the data or have Atlas connect to PostgreSQL and fetch data using a query you specify(Eg. Covid Status). 
* If you're connecting to PostgreSQL directly and rendering information, then make sure you use $lat,$lon and $radius accordingly in the query. Atlas will query your database with the appropriate values for latitude, longitude and radius depending on the visible state of the map. Also, you can specify autoRefresh which will ensure that the latest data is rendered as you pan the map. 
* You can also pass additional context to your search api by configuring custom search fields(Eg. Cases History). In this page, Atlas will render a custom search pane with those fields as input parameters so that you can enter those values and search for the same. Atlas will then pass those values in the input body of the POST request for the api to consume. 


```yaml
{
  "defaultLocation": "12.919575838058408,77.59907484054567",
  "title": "ATLAS",
  "favicon": "/resources/icons/favicon.ico",
  "logo": "/resources/icons/bounce.png",
  "zoom": "15",
  "tabs": [
    {
      "page": "Demo",
      "path": "/",
      "searchPage": "true",
      "searchText": "Search",
      "searchUrl": "/test/search",
      "autoRefresh": "true",
      "help": "This page shows a small peek into Atlas. Go ahead and configure in Options to setup your own maps."
    },
    {
      "page": "Test Draw Objects",
      "pageId": "Covid19",
      "path": "/draw_test",
      "autoRefresh": "false",
      "help": "Draw paths, fences, circles, markers",
      "auth": "open",
      "zoom": 5,
      "editControl": {
        "editFenceUrl": "/health",
        "editFenceDataSchema": {
          "name": {
            "title": "Fence Name",
            "description": "Please specify a name to identify this geo fence",
            "type": "string"
          },
          "type": {
            "title": "Type",
            "description": "Fence type",
            "type": "string",
            "enum": [
              "Red Zone",
              "Black Zone",
              "Blue Zone"
            ]
          }
        },
        "isEditControlSupported": true
      }
    },
    {
      "tabName": "Covid19",
      "pages": [
        {
          "page": "Covid Status",
          "pageId": "Covid19",
          "path": "/covid19",
          "editControl": {
            "editFenceUrl": "/apis/test/drawnObjs",
            "isEditControlSupported": false
          },
          "geoJsonRecordConfig": {
            "jdbcUrl": "jdbc:postgresql://<db_host>:<db_port>/<db_name>",
            "dbUsername": "<db_username>",
            "dbPassword": "<db_password>",
            "schema": "public",
            "table": "cases",
            "geoJsonSqlQuery": "select st_asgeojson(data) as geojson, * from cases where ST_DWithin(fence::geography, ST_MakePoint($lon,$lat)::geography, $radius)"
          },
          "autoRefresh": "true",
          "help": "Move around the map and Atlas will load the information around those coordinates",
          "auth": "open",
          "defaultLocation": "17.62308179131177,77.95898437500001",
          "zoom": 6
        },
        {
          "page": "Cases History",
          "pageId": "Covid19",
          "path": "/covid19_testing",
          "searchUrl": "/apis/corona/testcentres/",
          "autoRefresh": "true",
          "help": "Move around the map and Atlas will load the information around those coordinates",
          "auth": "open",
          "searchDataSchema": {
            "cities": {
              "title": "cities",
              "description": "",
              "type": "string",
              "enum": [
                "New Delhi",
                "Mumbai",
                "Bangalore",
                "Chennai",
                "Kolkata",
                "Hyderabad",
                "Ahmedabad"
              ]
            },
            "from": {
              "title": "From",
              "description": "Cases Data From",
              "type": "datetime-local"
            },
            "to": {
              "title": "To",
              "description": "Cases Data To",
              "type": "datetime-local"
            }
          },
          "defaultLocation": "17.62308179131177,77.95898437500001",
          "zoom": 6
        }
      ],
      "zoom": 0
    }
  ]
}
```