# Proyecto Final - Regresión y Clasificación

## Descripción
El objetivo de este proyecto es analizar una base de datos compuesta de 1000 estudiantes y 11 variables para intentar comprender los factores que tienen influencia en el resultado académico y crear modelos predictivos para dos metas:
- Predicción de la nota final (Regresión)
- Clasificación de aprobación (Clasificación)

El proyecto se desarrolló en un Jupyter Notebook en el que se sigue un proceso de EDA, limpieza, preprocesamiento y modelado.

## Dataset
El dataset usado para este proyecto se llama 'dataset_estudiante.csv' y tiene variables relacionadas con hábitos, notas previas, características personales y maneras de estudio de los estudiantes.

### Variables numéricas:
- horas_estudio_semanal
- nota_anterior
- tasa_asistencia
- horas_sueno (contiene nulos)
- edad
- nota_final
- aprobado

### Variables categóricas:  
- nivel_dificultad  
- tiene_tutor  
- horario_estudio_preferido (contiene nulos)
- estilo_aprendizaje (contiene nulos)

## Metodología

## Librerías
- Python
- NumPy, Pandas
- Matplotlib, Seaborn
- scikit-learn:
  - ColumnTransformer
  - Pipeline
  - SimpleImputer
  - StandardScaler
  - OneHotEncoder
  - Ridge
  - LogisticRegression
  - GridSearchCV

### 1. Análisis Exploratorio de Datos (EDA)
Incluyó:
- Revisión de duplicados (0 encontrados)
- Análisis de valores nulos por columna
- Histogramas para variables numéricas
- Box plots para detección de outliers
- Gráficos de barras para variables categóricas

### 2. Preprocesamiento
- Separación de variables numéricas y categóricas
- 'SimpleImputer' para nulos
- 'StandardScaler' para variables numéricas
- 'OneHotEncoder' para categóricas  
- Uso de 'ColumnTransformer'
- Pipelines completos para garantizar consistencia

### 3. Modelos Implementados

#### a. Regresión para predicción de la nota final
Modelo:
- Ridge Regression

#### b. Clasificación para predicción de 'aprobado'
Modelo:
- Logistic Regression + GridSearchCV
- Métrica principal: F1 Score
- Métricas adicionales: Accuracy, Precision, Recall, ROC-AUC

## Resultados
- El EDA reveló patrones relevantes, distribuciones, outliers y presencia de nulos en variables clave
- La regresión permitió estimar notas finales con un enfoque robusto
- La clasificación optimizada logró distinguir correctamente entre aprobados y no aprobados

## Conclusiones
Este proyecto ofrece una mejor visión del rendimiento académico desde varias perspectivas:

- Exploratoria: comprensión del comportamiento de los datos y detección de problemas comunes
- Predictiva: estimación de notas finales y probabilidades de aprobación