
# P5 - Tablero de control de calidad

- Version inicial: 7793cff
- Version evaluada: 0e506ad
- Responsable: gsayag

## Indicadores de calidad

| Indicador | Linea base | Valor final | Meta | Evidencia | Decision |
|---|---|---|---|---|---|
| Pruebas aprobadas | 75 % | 100 % | 100 % | E01 y E02 | Cumple |
| Trazabilidad validada | 66.7 % | 100 % | 100 % | P4 | Cumple |
| Defectos altos abiertos | 1 | 0 | 0 | INC-01 | Cumple |
| Hallazgos de Ruff | 0 | 0 | 0 | E01 y E02 | Cumple |
| Pruebas sin ejecutar | 0 | 0 | 0 | E01 y E02 | Cumple |

## Calculo de indicadores

- Pruebas iniciales: (3/4) x 100 = 75 %.
- Pruebas finales: (4/4) x 100 = 100 %.
- Trazabilidad inicial: (2/3) x 100 = 66.7 %.
- Trazabilidad final: (3/3) x 100 = 100 %.
- Defectos altos: disminucion de 1 a 0.
- Analisis estatico: cero hallazgos en ambas ejecuciones.

## Evidencias

- [E01](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46261251017/job/141341245234)
- [E02](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46263184051/job/141347229826)
- [INC-01](https://github.com/gsayag/laboratorio-10-cmmi/issues/1)
- [Matriz P4](P4-matriz-trazabilidad.md)

## Decision

La version 0e506ad cumple las cuatro metas obligatorias y es candidata a liberacion.

Se registra una advertencia de GitHub Actions relacionada con Node.js 20 como oportunidad de mejora, sin afectar los resultados de Ruff y unittest.
