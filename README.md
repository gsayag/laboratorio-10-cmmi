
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

Pendiente de ejecución del laboratorio.

## 7. Decisión de liberación

Pendiente de verificación de los criterios de calidad.
