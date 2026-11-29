
# Laboratorio 10 - Implementación de Modelo de Calidad de Software

## Datos generales

- Universidad: Universidad Nacional de San Agustín de Arequipa
- Escuela: Ingeniería de Sistemas
- Estudiante: Cristian Raul Saya Vargas
- Laboratorio: 10
- Modelo de calidad: CMMI

## 1. Objetivo

Implementar y validar un proceso ágil de calidad de software mediante prácticas seleccionadas de CMMI, utilizando control de versiones, gestión de tareas, análisis estático y pruebas automatizadas.

## 2. Caso de estudio

Una tienda aplica un descuento de S/ 10 a compras iguales o superiores a S/ 100. Los montos negativos deben ser rechazados.

## 3. Diagnóstico inicial de brechas

| ID | Brecha inicial | Acción de mejora |
|---|---|---|
| BRE-01 | Ausencia de un proceso de calidad documentado y criterios de aceptación formalizados. | Definir el proceso, los requisitos y los criterios de cierre. |
| BRE-02 | Ausencia de controles automatizados y trazabilidad de defectos. | Implementar Ruff, unittest, GitHub Actions y GitHub Issues. |

## 4. Requisitos y criterios de aceptación

| ID | Requisito | Entrada | Resultado esperado | Prueba |
|---|---|---|---|---|
| RQ-01 | Compra sin descuento | 99 | 99 | test_menor |
| RQ-02 | Compra con descuento | 100 | 90 | test_umbral |
| RQ-02 | Compra con descuento | 101 | 91 | test_mayor |
| RQ-03 | Rechazar monto negativo | -1 | ValueError | test_negativo |

## 5. Herramientas utilizadas

- GitHub
- GitHub Projects
- GitHub Issues
- GitHub Actions
- Python 3.12
- Ruff
- unittest


## 6. Evidencias

### Versiones evaluadas

- Version inicial: 7793cff.
- Version corregida: 0e506ad.

### Ejecuciones automatizadas

- [E01 - Primera ejecucion fallida](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46261251017/job/141341245234)
- [E02 - Segunda ejecucion aprobada](https://github.com/gsayag/laboratorio-10-cmmi/actions/runs/46263184051/job/141347229826)
- [INC-01 - Registro del defecto](https://github.com/gsayag/laboratorio-10-cmmi/issues/1)
- [Commit correctivo](https://github.com/gsayag/laboratorio-10-cmmi/commit/0e506ad)

### Plantillas del proceso

- [P1 - Ficha del proceso](documentacion/P1-ficha-proceso.md)
- [P2 - Tablero Kanban](documentacion/P2-tablero-kanban.md)
- [P3 - Registro de incidencia](documentacion/P3-incidencia.md)
- [P4 - Matriz de trazabilidad](documentacion/P4-matriz-trazabilidad.md)
- [P5 - Tablero de control](documentacion/P5-tablero-control.md)
- [P6 - Acta de revision y mejora](documentacion/P6-acta-revision-mejora.md)

## 7. Resultados finales

| Indicador | Linea base | Version corregida | Meta |
|---|---|---|---|
| Pruebas aprobadas | 75 % | 100 % | 100 % |
| Trazabilidad validada | 66.7 % | 100 % | 100 % |
| Defectos altos abiertos | 1 | 0 | 0 |
| Hallazgos de Ruff | 0 | 0 | 0 |

## 8. Decision de liberacion

Se autoriza la liberacion del piloto correspondiente al commit 0e506ad, debido al cumplimiento de las cuatro metas de calidad establecidas.

Las modificaciones posteriores corresponden a la documentacion de las evidencias.

La evaluacion realizada es una autoevaluacion didactica y no acredita formalmente el nivel 3 de madurez CMMI.

## 9. Cuestionario

### 1. Que evidencia del piloto demuestra que se aplico un proceso definido y que evidencia faltaria para demostrar su adopcion organizacional?

La ficha del proceso P1, el tablero Kanban, los requisitos documentados, los registros de las pruebas y la gestion de la incidencia INC-01 demuestran que se siguio un proceso definido.

Sin embargo, para demostrar su adopcion organizacional seria necesario contar con evidencias de su aplicacion sostenida en diferentes proyectos, capacitacion del personal, revisiones independientes y registros historicos que demuestren que el proceso forma parte del trabajo habitual de la organizacion.

### 2. Como se distingue la verificacion del codigo de la validacion de RQ-02 en el caso trabajado?

La verificacion permite comprobar que el codigo cumple las reglas tecnicas y funcionales establecidas mediante Ruff y las pruebas unitarias.

La validacion de RQ-02 comprueba especificamente que la regla de negocio satisface la necesidad del usuario: aplicar un descuento de S/ 10 a compras iguales o superiores a S/ 100.

En la primera ejecucion, Ruff aprobo el codigo, pero test_umbral fallo porque una compra de S/ 100 devolvia 100 en lugar de 90. Despues de la correccion, las pruebas test_umbral y test_mayor aprobaron, permitiendo validar RQ-02.

### 3. Que decision corresponde si las cuatro pruebas aprueban, pero falta evidencia del analisis estatico de la version final?

La liberacion debe permanecer pendiente, porque la regla exige el cumplimiento de las cuatro metas obligatorias y evidencias correspondientes a la misma version evaluada.

Aunque las cuatro pruebas unitarias hayan aprobado, no se puede confirmar que el analisis estatico tenga cero hallazgos si no existe evidencia de su ejecucion.

La accion correctiva consiste en ejecutar Ruff sobre la version final, conservar sus resultados y realizar nuevamente la revision de liberacion.

## 10. Conclusiones

- La automatizacion permitio detectar oportunamente un defecto funcional.
- El analisis estatico y las pruebas unitarias son controles complementarios.
- La trazabilidad permitio relacionar requisitos, defectos, cambios y resultados.
- El proceso definido facilito una decision de liberacion sustentada en evidencias.
- La mejora continua requiere revisar los hallazgos y aplicar acciones en ciclos posteriores.


Pendiente de ejecución del laboratorio.

## 7. Decisión de liberación

Pendiente de verificación de los criterios de calidad.
