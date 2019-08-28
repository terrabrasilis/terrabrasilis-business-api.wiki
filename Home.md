## Business API

The business api is the component responsible to provide the JSON to configuration the startup of WebMap application.

As part of documentation of API, one page on Swagger is maintained together code and can be accessed, only internaly, [ by that link](http://terrabrasilis2.dpi.inpe.br:13003/swagger-ui.html).

The MongoDB was used as storage tier to keep the JSON documents that represents the configurations.

There are two ways to manage these JSON data.

- A MongoDB client (we recommend the [Compass](https://www.mongodb.com/products/compass));
- The business API itself (we recommend the [Postman](https://www.getpostman.com/downloads/) to run the api request);

The collection of Postman configuration request can be found [inside the terrabrasilis repository](business-api/postman).

### One use case as an example

The steps to insert new configurations for two Visions and its Layers and Datasources.

We use the Postman to run requests.


1.    Insert new Datasources

    ```js
    [
        {
	        "name": "PRODES Pampa",
	        "description": "PRODES Pampa Geospatial Data Server",
	        "host": "http://terrabrasilis.dpi.inpe.br/geoserver/prodes-pampa/ows",
	        "type": "OWS",
	        "metadata": "",
	        "enabled": true
        },
        {
	        "name": "PRODES Pantanal",
	        "description": "PRODES Pantanal Geospatial Data Server",
	        "host": "http://terrabrasilis.dpi.inpe.br/geoserver/prodes-pantanal/ows",
	        "type": "OWS",
	        "metadata": "",
	        "enabled": true
        }
    ]
    ```

2.    Create the layers, one by one, via POST request.

    2.1.    Use the Datasource identifiers, created on the step one, to put their references into respective Layers.

    ```
    Note: In this case the Downloads and Tools items was previously created.
    We can create the Download items in the future and put these identifiers into the respective Layers using the PUT request.
    ```

    List Layers of Pantanal, insert one by one.

    ```js
    {
        "name": "pantanal_accumulated_deforestation_up_to_2016",
        "title": "Accumulated Deforestation - up to 2016",
        "description": "Pantanal Biome Accumulated Deforestation - up to 2016",
        "attribution": "",
        "workspace": "prodes-pantanal",
        "metadata": "http://terrabrasilis.dpi.inpe.br/geonetwork/srv/por/catalog.search#/metadata/38a0e881-40f0-4785-8c6e-16d0f8575b8d",
        "capabilitiesUrl": "",
        "stackOrder": 1,
        "opacity": 1,
        "baselayer": false,
        "active": true,
        "enabled": true,
        "timeDimension": false,
        "downloads":[
          {
               "id":"5cd335ca740a4f000181030d"
          }
        ],
        "datasource": {
            "id": "5cd45db0aa127a00017de85c"
        },
        "tools": [
            {
                "id": "5c5d6293c4267d000128431d"
            },
            {
                "id": "5c5dc4a1c4267d0001284323"
            },
            {
                "id": "5c5d6293c4267d0001284320"
            },
            {
                "id": "5c5476e9e16438142572c47f"
            },
            {
                "id": "5c5d6293c4267d000128431f"
            },
            {
                "id": "5c5d6293c4267d000128431e"
            }
        ]
    }

    {
        "name": "pantanal_biome_border",
        "title": "Pantanal Biome Border",
        "description": "Pantanal Biome Border",
        "attribution": "",
        "workspace": "prodes-pantanal",
        "metadata": "",
        "capabilitiesUrl": "",
        "stackOrder": 2,
        "opacity": 1,
        "baselayer": false,
        "active": true,
        "enabled": true,
        "timeDimension": false,
        "datasource": {
            "id": "5cd45db0aa127a00017de85c"
        },
        "tools": [
            {
                "id": "5c5d6293c4267d000128431d"
            },
            {
                "id": "5c5dc4a1c4267d0001284323"
            },
            {
                "id": "5c5d6293c4267d0001284320"
            },
            {
                "id": "5c5476e9e16438142572c47f"
            },
            {
                "id": "5c5d6293c4267d000128431f"
            },
            {
                "id": "5c5d6293c4267d000128431e"
            }
        ]
    }
    ```

    List Layers of Pampa, insert one by one.
    
    ```js
    {
        "name": "pampa_accumulated_deforestation_up_to_2016",
        "title": "Accumulated Deforestation - up to 2016",
        "description": "Pampa Biome Accumulated Deforestation - up to 2016",
        "attribution": "",
        "workspace": "prodes-pampa",
        "metadata": "http://terrabrasilis.dpi.inpe.br/geonetwork/srv/por/catalog.search#/metadata/9b57c4fc-cc95-4ed6-860c-08cee2679dd7",
        "capabilitiesUrl": "",
        "stackOrder": 1,
        "opacity": 1,
        "baselayer": false,
        "active": true,
        "enabled": true,
        "timeDimension": false,
        "downloads":[
          {
               "id":"5ccca148cb7f167b0a288d8c"
          }
        ],
        "datasource": {
            "id": "5cd45db0aa127a00017de85b"
        },
        "tools": [
            {
                "id": "5c5d6293c4267d000128431d"
            },
            {
                "id": "5c5dc4a1c4267d0001284323"
            },
            {
                "id": "5c5d6293c4267d0001284320"
            },
            {
                "id": "5c5476e9e16438142572c47f"
            },
            {
                "id": "5c5d6293c4267d000128431f"
            },
            {
                "id": "5c5d6293c4267d000128431e"
            }
        ]
    }

    {
        "name": "pampa_biome_border",
        "title": "Pampa Biome Border",
        "description": "Pampa Biome Border",
        "attribution": "",
        "workspace": "prodes-pampa",
        "metadata": "",
        "capabilitiesUrl": "",
        "stackOrder": 2,
        "opacity": 1,
        "baselayer": false,
        "active": true,
        "enabled": true,
        "timeDimension": false,
        "datasource": {
            "id": "5cd45db0aa127a00017de85b"
        },
        "tools": [
            {
                "id": "5c5d6293c4267d000128431d"
            },
            {
                "id": "5c5dc4a1c4267d0001284323"
            },
            {
                "id": "5c5d6293c4267d0001284320"
            },
            {
                "id": "5c5476e9e16438142572c47f"
            },
            {
                "id": "5c5d6293c4267d000128431f"
            },
            {
                "id": "5c5d6293c4267d000128431e"
            }
        ]
    }
    ```

3.    Create the Visions via POST API, one by one.

    ```js
    {
      "name" : "Pantanal",
      "description" : "Prodes Pantanal Vision",
      "stackOrder" : 3,
      "enabled" : true,
      "tools":[],
      "downloads":[
          {
               "id":"5cd335ca740a4f000181030d"
          }
      ],
      "layers":[
            {
                "id": "5cd46876aa127a00017de865"
            },
            {
                "id": "5cd45fffaa127a00017de85e"
            }
       ]
    }

    {
      "name" : "Pampa",
      "description" : "Prodes Pampa Vision",
      "stackOrder" : 2,
      "enabled" : true,
      "tools":[],
      "downloads":[
          {
               "id":"5ccca148cb7f167b0a288d8c"
          }
      ],
      "layers":[
            {
                "id": "5cd46016aa127a00017de85f"
            },
            {
                "id": "5cd4602daa127a00017de860"
            }
       ]
    }
    ```

4.    Create or update the relationship **vision_to_vision**.

    4.1.    Exemplo to create new document via POST request.

    ```
    To create, use POST request via API;
    To update, use PUT request via API;
    ```

    ```js
    {
        "root": {
	        "id": "5c40fda10e9b2a14264e03a5"	
        },
        "visions": [
	        {
		        "id": "5c40fdce0e9b2a14264e03a6"
	        },
	        {
		        "id": "5c40fe3a0e9b2a14264e03a7"
	        },
	        {
		        "id": "5c9bd04ae2e106099a3fd5ee"
	        },
	        {
		        "id": "5cd460faaa127a00017de861"
	        },
	        {
		        "id": "5cd46155aa127a00017de863"
	        }
        ]
    }
    ```

    4.2.    Example to inser new Visions into relationship **vision_to_vision**

    ```js
    {
        "_id":"5c9bd3426d9f9d00010068c7",
        
        "visions": [
	        {
		        "id": "5cd460faaa127a00017de861"
	        },
	        {
		        "id": "5cd46155aa127a00017de863"
	        }
        ]
        
    }
    ```
