En los siguientes puntos se describe, por medio de ejemplos, la entrada y salida para consultar los datos de la gráfica de áreas por subzona hidrgráfica para un bioma dado.

El Endpoint para hacer uso de todos los templates listados en esta página es: `/corporacion_biomas/_search/template?filter_path=aggregations.areas.buckets,aggregations.total_area`

* Área por bioma:

  Body request:
  ```json
  {
    "id": "biomaBySZH",
    "params": {
      "bioma": "<bioma>"
    }
  }
  ```

  Example Response:
  ```json
  {
    "aggregations": {
      "total_area": {
        "value": 5077.0524842716995
      },
      "areas": {
        "buckets": [
          {
            "key": "Río Chicamocha",
            "doc_count": 10,
            "area": {
              "value": 4597.985171243699
            }
          },
          {
            "key": "Río Suárez",
            "doc_count": 1,
            "area": {
              "value": 479.067313028
            }
          }
        ]
      }
    }
  }
  ```
