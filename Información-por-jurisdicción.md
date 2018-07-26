En los siguientes puntos se describe, por medio de ejemplos, la entrada y salida para consultar los datos de la gráfica de áreas por jurisdicción.

Temporalmente el valor del parametro *id_car* siempre es "CORPOBOYACA"

* Área por bioma:

  Endpoint: `/corporacion_biomas/_search/template?filter_path=aggregations.areas.buckets,aggregations.total_area`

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
      "areas": {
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
* Área por factor de compensación:

  Endpoint: `/corporacion_biomas/_search/template?filter_path=aggregations.areas.buckets,aggregations.total_area`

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
      "areas": {
        "buckets": [
          {
            "key": "4.5",
            "doc_count": 64,
            "area": {
              "value": 9617.518301931379
            }
          },
          {
            "key": "5.0",
            "doc_count": 29,
            "area": {
              "value": 2017.64192395079
            }
          },
          ...
        ]
      }
    }
  }
  ```
* Área por distrito:

  Endpoint: `/corporacion_distritos/_search/template?filter_path=aggregations.areas.buckets,aggregations.total_area`

  Body request:
  ```json
  {
    "id": "carByDistritoArea",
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
        "value": 1611034.09333048
      },
      "areas": {
        "buckets": [
          {
            "key": "Altoandino cordillera oriental",
            "doc_count": 1,
            "area": {
              "value": 472295.798552602
            }
          },
          {
            "key": "Altoandino influencia llanera",
            "doc_count": 1,
            "area": {
              "value": 97838.9009363924
            }
          },
          ...
        ]
      }
    }
  }
  ```
