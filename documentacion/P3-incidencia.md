
# P3 - Registro de incidencia

| Campo | Valor |
|---|---|
| ID | INC-01 |
| Requisito | RQ-02 |
| Prueba | test_umbral |
| Version inicial | 7793cff |
| Entrada | 100 |
| Resultado esperado | 90 |
| Resultado observado | 100 |
| Severidad | Alta |
| Responsable | gsayag |
| Estado | Abierto |
| Causa | Condicion monto > 100 |
| Cambio correctivo | Cambiar a monto >= 100 |
| Commit correctivo | Pendiente |
| Segunda ejecucion | Pendiente |

## Reproducción

Ejecutar python -m unittest -v y verificar el fallo de test_umbral.

## Evidencia de la linea base

[Primera ejecucion de GitHub Actions](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46261251017/job/141341245234)

## Resultados observados

- Pruebas ejecutadas: 4.
- Pruebas aprobadas: 3.
- Pruebas fallidas: 1.
- Porcentaje de aprobacion: 75 %.
- Prueba fallida: test_umbral.
- Error: AssertionError: 100 != 90.

## Verificacion del cambio

Pendiente de correccion y segunda ejecucion.
