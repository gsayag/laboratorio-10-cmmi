
# P6 - Acta de revision y mejora

## Identificacion

- Fecha: 29/11/2026
- Version evaluada: 0e506ad
- Responsable: gsayag
- Tipo de evaluacion: Autoevaluacion didactica del piloto CMMI.

## Lista de revision

| Criterio | Estado | Evidencia | Hallazgo |
|---|---|---|---|
| Proceso definido | Cumple | P1 y P2 | Proceso documentado con responsabilidades y criterios de cierre |
| Aplicacion demostrada | Cumple | P3, E01 y E02 | Defecto detectado, registrado, corregido y verificado |
| Evidencia coherente | Cumple | P4 y P5 | Indicadores vinculados a las versiones evaluadas |
| Preparacion organizacional | Parcial | P1 | Falta demostrar adopcion sostenida, formacion y revision independiente |

## Evaluacion de la liberacion

| Criterio | Resultado | Estado |
|---|---|---|
| Pruebas aprobadas al 100 % | 4 de 4 | Cumple |
| Trazabilidad validada al 100 % | 3 de 3 | Cumple |
| Defectos altos abiertos | 0 | Cumple |
| Hallazgos de Ruff | 0 | Cumple |
| Coherencia de version | 0e506ad | Cumple |

## Plan de mejora

| ID | Hallazgo | Accion | Responsable | Plazo | Indicador |
|---|---|---|---|---|---|
| M01 | Advertencia de Node.js 20 | Actualizar las acciones a versiones compatibles y repetir los controles | gsayag | 06/12/2026 | Cero advertencias de incompatibilidad |
| M02 | Ausencia de revision independiente | Solicitar una revision por otro integrante | gsayag | 06/12/2026 | Una revision documentada |
| M03 | Adopcion organizacional no demostrada | Aplicar el proceso en otro proyecto piloto y conservar evidencias | gsayag | 13/12/2026 | Un proyecto adicional evaluado |
| M04 | Formacion no documentada | Elaborar una guia del proceso y registrar una actividad de capacitacion | gsayag | 13/12/2026 | Una actividad documentada |

## Evidencias

- [P1 - Ficha del proceso](P1-ficha-proceso.md)
- [P2 - Tablero Kanban](P2-tablero-kanban.md)
- [P3 - Incidencia](P3-incidencia.md)
- [P4 - Trazabilidad](P4-matriz-trazabilidad.md)
- [P5 - Indicadores](P5-tablero-control.md)
- [Ejecucion final](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46263184051/job/141347229826)

## Decision de liberacion

Se autoriza la liberacion del piloto correspondiente a la version 0e506ad, debido al cumplimiento de las cuatro metas obligatorias de calidad.

La aprobacion corresponde exclusivamente al caso piloto y no representa una certificacion ni una calificacion formal de madurez CMMI nivel 3.

## Conclusion

El proceso permitio detectar un defecto funcional que no fue identificado por el analisis estatico, registrar su impacto, implementar una correccion y verificar el cumplimiento de los requisitos mediante evidencias reproducibles.
