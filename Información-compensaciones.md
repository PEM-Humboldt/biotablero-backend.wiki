En los siguientes puntos se describe, por medio de ejemplos, la entrada y salida para consultar los datos de la gráfica de qué y cuánto compensar.

* Qué y cuánto compensar:

  Endpoint: `/biomas_compensaciones/_search/template?filter_path=hits.hits.fields,aggregations`

  Body request:
  ```json
  {
    "id": "queYCuantoCompensar",
    "params": {
      "field": "BIOMA_IAVH",
      "order": "asc"
    }
  }
  ```

  Example Response:
  ```json
  {
    "hits": {
      "hits": [
        {
          "fields": {
            "SECUNDARIA_COMPENSAR": [
              0.0
            ],
            "TOTAL_AFECTADA": [
              0.6047906130999999
            ],
            "SECUNDARIA_AFECTADA": [
              0.0
            ],
            "NATURAL_AFECTADA": [
              0.5802344862
            ],
            "PORCENT_AFECTACION": [
              9.308789E-4
            ],
            "FACT_COMP": [
              5.25
            ],
            "NATURAL_COMPENSAR": [
              3.0462310525499996
            ],
            "TOTAL_COMPENSAR": [
              3.0707871792
            ],
            "BIOMA_IAVH": [
              "Hidrobioma Altoandino cordillera oriental"
            ],
            "TRANSFORMADA_COMPENSAR": [
              0.0245561269
            ],
            "TRANSFORMADA_AFECTADA": [
              0.0245561269
            ]
          }
        },
        ...
      ]
    },
    "aggregations": {
      "total_area": {
        "value": 649.6984882328001
      }
    }
  }
  ```

* Dónde compensar:

  * Información para el árbol de decisión del cómo

    Vale la pena aclarar que este endpoint no está en la capcidad de responder a volumenes de datos (resultados) muy altos, cuando eso pase es necesario implentar otra estrategia

    Endpoint: `/proyecto_sogamoso/_search/template?filter_path=aggregations.szh.buckets.key,aggregations.szh.buckets.car.buckets.key,aggregations.szh.buckets.car.buckets.results.hits.hits._source`

    Body request:
    ```json
    {
      "id": "donde_compensar_sogamoso"
    }
    ```

    Example Response:
    ```json
    {
      "aggregations": {
        "szh": {
          "buckets": [
            {
              "key": "Río Suárez",
              "car": {
                "buckets": [
                  {
                    "key": "Corporacion Autonoma Regional de Cundinamarca",
                    "results": {
                      "hits": {
                        "hits": [
                          {
                            "_source": {
                              "SZH": 2401,
                              "ESTRATEGIA": "Recuperación fuera de áreas SINAP",
                              "NOMSZH": "Río Suárez",
                              "GROUPS": "1215.00000",
                              "HA_ES_EJ": "200.55520",
                              "PDD_SUM": 121,
                              "BIOMA_IAvH": "Orobioma Andino Altoandino cordillera oriental",
                              "ID_ESTRA": 5,
                              "IDCAR": "CAR",
                              "NOMCAR": "Corporacion Autonoma Regional de Cundinamarca"
                            }
                          },
                          ...
                        ]
                      }
                    }
                  },
                  ...
                ]
              }
            },
            ...
          ]
        }
      }
    }
    ```
