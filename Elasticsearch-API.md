ELASTIC SEARCH API
==================

## "Endpoints"

Existen templates para facilitar las consultas a elasticsearch, sin embargo, el filtrado de los objetos respuesta debe hacerse como un parametro en la url.

* ### Datos para gráficas de barra dentro de una jurisdicción:
  
  En los siguientes puntos se describe como hacer uso de cada template, tener en cuenta que hay nombres que cambian dentro del parametro "filter_path" en la url.

  Temporalmente el valor del parametro *id_car* siempre es "CORPOBOYACA"

  * Área por bioma: `/_search/template?filter_path=aggregations.by_bioma.buckets,aggregations.total_area`

    Tener en cuenta que la información de cada bioma está dentro del objecto "by_bioma" (dentro de "buckets").
  
    Body request:
    ```json
    {
      "id": "carByBiomaArea",
      "params": {
        "id_car": "<id_car>"
      }
    }
    ```

    Example Response:
    ```json
    {
      "aggregations": {
        "by_bioma": {
          "buckets": [
            {
              "key": "Orobioma Andino Altoandino cordillera oriental",
              "doc_count": 164,
              "area": {
                "value": 106118.02820101002
              }
            },
            {
              "key": "Orobioma de Paramo Altoandino cordillera oriental",
              "doc_count": 129,
              "area": {
                "value": 107184.93601248572
              }
            },
            ...
          ]
        },
        "total_area": {
          "value": 1611034.0934433707
        }
      }
    }
    ```
  * Área por factor de compensación: `/_search/template?filter_path=aggregations.by_fc.buckets,aggregations.total_area`

    Tener en cuenta que la información de cada factor de compensación está dentro del objecto "by_fc" (dentro de "buckets").
  
    Body request:
    ```json
    {
      "id": "carByFCArea",
      "params": {
        "id_car": "<id_car>"
      }
    }
    ```

    Example response:
    ```json
    {
      "aggregations": {
        "total_area": {
          "value": 1611034.0934433707
        },
        "by_fc": {
          "buckets": [
            {
              "key": 4.25,
              "doc_count": 47,
              "area": {
                "value": 3002.4418652250397
              }
            },
            {
              "key": 4.5,
              "doc_count": 17,
              "area": {
                "value": 6615.07643670634
              }
            },
            ...
          ]
        }
      }
    }
    ```
