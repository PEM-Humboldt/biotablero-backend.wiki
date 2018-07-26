En los siguientes puntos se describe, por medio de ejemplos, la entrada y salida para consultar los datos de la gráfica de qué y cuánto compensar.

* Qué y cuánto compensar:

  Endpoint: `/biomas_compensaciones/_search/template?filter_path=hits.hits.fields`

  Body request:
  ```json
  {
    "id": "queYCuantoCompensar"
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
        {
          "fields": {
            "SECUNDARIA_COMPENSAR": [
              0.0
            ],
            "TOTAL_AFECTADA": [
              32.6230842879
            ],
            "SECUNDARIA_AFECTADA": [
              0.0
            ],
            "NATURAL_AFECTADA": [
              6.4029587975
            ],
            "FACT_COMP": [
              8.0
            ],
            "NATURAL_COMPENSAR": [
              51.22367038
            ],
            "TOTAL_COMPENSAR": [
              77.4437958704
            ],
            "BIOMA_IAVH": [
              "Orobioma Andino Cordillera oriental Magdalena medio"
            ],
            "TRANSFORMADA_COMPENSAR": [
              26.2201254904
            ],
            "TRANSFORMADA_AFECTADA": [
              26.2201254904
            ]
          }
        },
        ...
      ]
    }
  }
  ```

* Dónde compensar:

  * Información de agrupación

    Endpoint: `/biomas_compensaciones/_search/template?filter_path=hits.hits._source`

    Body request:
    ```json
    {
      "id": "dondeCompensar"
    }
    ```

    Example Response:
    ```json
    {
      "hits": {
        "hits": [
          {
            "_source": {
              "PORCENT_AFECTACION": "0.0009308789",
              "FACT_COMP": "5.25",
              "BIOMA_IAVH": "Hidrobioma Altoandino cordillera oriental"
            }
          },
          {
            "_source": {
              "PORCENT_AFECTACION": "0.0502126523",
              "FACT_COMP": "8.0",
              "BIOMA_IAVH": "Orobioma Andino Cordillera oriental Magdalena medio"
            }
          },
          ...
        ]
      }
    }
    ```

  * Información para el árbol de decisión del cómo

    Vale la pena aclarar que este endpoint no está en la capcidad de responder a volumenes de datos (resultados) muy altos, cuando eso pase es necesario implentar otra estrategia

    Endpoint: `/proyecto_sogamoso/_search/template?filter_path=aggregations.car.buckets.key,aggregations.car.buckets.szh.buckets.key,aggregations.car.buckets.szh.buckets.results.hits.hits._source`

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
        "car": {
          "buckets": [
            {
              "key": "Corporacion Autonoma Regional de Santander",
              "szh": {
                "buckets": [
                  {
                    "key": "Río Opón",
                    "results": {
                      "hits": {
                        "hits": [
                          {
                            "_source": {
                              "SZH": 2314,
                              "ESTRATEGIA": "Rehabilitación fuera de áreas SINAP",
                              "NOMSZH": "Río Opón",
                              "GROUPS": "2327.00000",
                              "HA_ES_EJ": "752.21020",
                              "PDD_SUM": 232,
                              "BIOMA_IAvH": "Zonobioma Humedo Tropical Magdalena medio y depresión momposina",
                              "ID_ESTRA": 7,
                              "IDCAR": "CAS",
                              "NOMCAR": "Corporacion Autonoma Regional de Santander"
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
