En los siguientes puntos se describe, por medio de ejemplos, la entrada y salida para consultar los datos de la gráfica de qué y cuánto compensar.

El Endpoint para hacer uso de todos los templates listados en esta página es: `/_search/template?filter_path=hits.hits.fields`

* Qué y cuánto compensar:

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
