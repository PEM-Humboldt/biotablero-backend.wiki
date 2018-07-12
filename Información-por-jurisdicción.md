En los siguientes puntos se describe como hacer uso de cada template.

El Endpoint para hacer uso de todos los templates listados en esta página es: `/_search/template?filter_path=aggregations.areas.buckets,aggregations.total_area`

Temporalmente el valor del parametro *id_car* siempre es "CORPOBOYACA"

* Área por bioma:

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
