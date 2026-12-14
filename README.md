# Análisis de asistencia laboral y detección de inconsistencias en las marcaciones

**Estudiante:** Julieta Burgueño  
**Curso:** Data Science I – Fundamentos para la Ciencia de Datos  
**Institución:** Coderhouse

## 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar los registros de asistencia laboral e identificar posibles patrones asociados a las inconsistencias en las marcaciones.

La propuesta surge de la experiencia en el control operativo de asistencia laboral y busca aplicar herramientas de Data Science para contribuir a la optimización de los procesos de revisión y control.

El objetivo final es desarrollar un modelo de clasificación binaria que permita anticipar la probabilidad de que un turno presente inconsistencias.

## 2. Origen del dataset

- **Nombre:** Workforce Attendance & Overtime Operations Analysis.
- **Autor:** Brenton Nelson.
- **Fuente:** GitHub.
- **Archivo:** workforce_attendance_sample.csv.
- **Cantidad de registros:** 7.079.
- **Cantidad de variables originales:** 59.
- **Variable objetivo:** data_quality_issue_flag.

[Repositorio original del dataset](https://github.com/nelsonkbrenton-BA/Workforce-Attendance-Analysis)

El dataset contiene información sintética sobre asistencia laboral, horarios, turnos, ausencias e inconsistencias. No se utiliza información confidencial de ninguna organización real.

## 3. Herramientas utilizadas

- Python.
- Pandas.
- Google Colab.
- Jupyter Notebook.
- GitHub.

## 4. Limpieza y transformación de datos

Durante esta etapa se realizaron las siguientes operaciones:

- Diagnóstico inicial de la estructura del dataset.
- Identificación y tratamiento de valores nulos.
- Verificación de registros duplicados.
- Conversión de fechas y horarios.
- Normalización de variables categóricas.
- Eliminación de columnas innecesarias.
- Verificación de la integridad de los datos.

### Resultados de la limpieza

| Indicador | Dataset original | Dataset limpio |
|---|---:|---:|
| Registros | 7.079 | 7.079 |
| Variables | 59 | 56 |
| Valores nulos | 21.658 | 920 |
| Filas duplicadas | 0 | 0 |
| Registros con inconsistencias | 148 | 148 |

Se logró reducir la cantidad de valores nulos en un 95,75 %, conservando todos los registros originales.

Los valores faltantes restantes se mantuvieron de manera intencional debido a su relevancia para el análisis de las inconsistencias.

## 5. Principales hallazgos

Mediante operaciones de agrupación con Pandas se identificaron los siguientes resultados:

- El turno nocturno presenta la mayor tasa de inconsistencias, con un 2,85 %.
- El centro de distribución registra la mayor tasa entre las ubicaciones analizadas, con un 2,39 %.
- Los sábados y domingos presentan las mayores tasas de inconsistencias, con un 3,07 % y un 2,76 %, respectivamente.
- La falta de marcaciones de entrada y salida representa el 52,70 % de las inconsistencias identificadas.
- La variable objetivo presenta un marcado desbalance: únicamente el 2,09 % de los registros contiene inconsistencias.

Estos hallazgos son exploratorios y no implican relaciones causales.

## 6. Archivos del repositorio

| Archivo | Descripción |
|---|---|
| README.md | Documentación general del proyecto. |
| workforce_attendance_sample.csv | Dataset original. |
| Burgueño_Julieta_PreEntrega_4.ipynb | Notebook de limpieza y análisis exploratorio de datos. |

## 7. Reproducción del análisis

1. Abrir el notebook en Google Colab.
2. Ejecutar todas las celdas en orden.
3. El dataset se carga automáticamente desde su fuente pública.

## 8. Próximas etapas

- Análisis exploratorio mediante visualizaciones.
- Análisis estadístico.
- Preprocesamiento de variables.
- Tratamiento del desbalance de clases.
- Desarrollo de modelos de clasificación.
- Evaluación del desempeño predictivo.

## 9. Estado del proyecto

Proyecto académico en desarrollo.

Etapa actual: Pre-entrega 4 — Limpieza y Análisis Exploratorio de Datos con Pandas.

---

Desarrollado por Julieta Burgueño — 2026.
