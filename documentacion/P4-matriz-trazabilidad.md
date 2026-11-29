
# P4 - Matriz de trazabilidad

## Versiones evaluadas

- Version inicial: 7793cff
- Version corregida: 0e506ad
- Responsable: gsayag

## Evidencias

- [E01 - Primera ejecucion](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46261251017/job/141341245234)
- [E02 - Segunda ejecucion](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46263184051/job/141347229826)
- [INC-01](https://github.com/gsayag/laboratorio-10-cmmi/issues/1)

## Linea base

| Requisito | Criterio | Prueba | Version | Ejecucion | Resultado | Incidencia |
|---|---|---|---|---|---|---|
| RQ-01 | 99 devuelve 99 | test_menor | 7793cff | E01 | Aprobado | Ninguna |
| RQ-02 | 100 devuelve 90 | test_umbral | 7793cff | E01 | Fallido | INC-01 |
| RQ-02 | 101 devuelve 91 | test_mayor | 7793cff | E01 | Aprobado | INC-01 |
| RQ-03 | -1 genera ValueError | test_negativo | 7793cff | E01 | Aprobado | Ninguna |

## Version corregida

| Requisito | Criterio | Prueba | Version | Ejecucion | Resultado | Incidencia |
|---|---|---|---|---|---|---|
| RQ-01 | 99 devuelve 99 | test_menor | 0e506ad | E02 | Aprobado | Ninguna |
| RQ-02 | 100 devuelve 90 | test_umbral | 0e506ad | E02 | Aprobado | INC-01 |
| RQ-02 | 101 devuelve 91 | test_mayor | 0e506ad | E02 | Aprobado | INC-01 |
| RQ-03 | -1 genera ValueError | test_negativo | 0e506ad | E02 | Aprobado | Ninguna |

## Resultados

- Trazabilidad inicial: 2/3 = 66.7 %.
- Trazabilidad final: 3/3 = 100 %.

Los tres requisitos quedaron validados mediante pruebas automatizadas y evidencias vinculadas a la version evaluada.
