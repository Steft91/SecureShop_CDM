# Informe actualizado — Detector explicable de código vulnerable

## 1. Introducción y objetivo

Este taller aplica técnicas de minería de datos e inteligencia artificial explicable para clasificar fragmentos de código como `seguro` o `vulnerable`.

El modelo utiliza TF-IDF para convertir el código fuente en características numéricas, Regresión Logística para realizar la clasificación binaria y LIME para explicar las predicciones.

Este informe distingue entre las instrucciones generales de `Actividad_Taller_01.md` y las actividades implementadas en `Taller_01_Actividad_Reto.ipynb`.

## 2. Secuencia de actividades realizadas

El notebook contiene primero las actividades de construcción del modelo y después una sección específica para cumplir el reto solicitado.

### Actividad 1: preparación del ambiente

Se importaron las librerías necesarias para manipulación de datos, visualización, aprendizaje automático y explicabilidad:

- `pandas` y `numpy`;
- `scikit-learn`;
- `matplotlib` y `seaborn`;
- `lime`.

### Actividad 2: carga y exploración del dataset

Se cargó el dataset de vulnerabilidades de Kaggle y se revisaron sus columnas, valores nulos, distribución de etiquetas y ejemplos.

El diagnóstico posterior mostró que el dataset tenía 1000 filas, pero únicamente 10 fragmentos vulnerables únicos, repetidos en distintas filas. Además, solo incluía SQL Injection y XSS como tipos de vulnerabilidad.

### Actividad 3: preparación de datos

Se normalizaron las etiquetas para representar las clases `seguro` y `vulnerable`. También se identificó la columna utilizada como entrada del modelo.

Durante el diagnóstico se detectó que el modelo original utilizaba `Preprocessed Tokens` en lugar de `Code Snippet`, es decir, una representación con formato de lista de Python y no el código fuente original.

### Actividad 4: entrenamiento del modelo original

El modelo base se construyó con:

- `TfidfVectorizer`;
- Regresión Logística;
- clasificación binaria entre `seguro` y `vulnerable`.

El entrenamiento inicial produjo una accuracy de 1.0 en su conjunto de prueba. Sin embargo, este resultado era engañoso debido a duplicación de fragmentos y fuga de información mediante marcas como `# safe_example_N`.

### Actividad 5: evaluación inicial

Se calcularon accuracy, precision, recall y F1, además de una tabla de errores. Esta etapa permitió observar que el modelo podía obtener un resultado aparentemente perfecto sin generalizar correctamente a código nuevo.

### Actividad 6: explicabilidad inicial con LIME

Se utilizó LIME para mostrar los tokens que influían positiva o negativamente en predicciones individuales. Esta etapa sirvió para comprender el comportamiento local del modelo y preparar la interpretación de los casos del reto.

### Actividad 7: prueba exploratoria con fragmentos propios

Esta actividad corresponde a una prueba libre del notebook. Se ingresaron fragmentos propios para observar cómo reaccionaba el modelo.

Estos ejemplos son exploratorios y no constituyen la muestra oficial de 10 fragmentos exigida por la actividad de reto.

### Actividad 8: explicación LIME de fragmentos vulnerables

Se agregaron fragmentos vulnerables adicionales y se generaron explicaciones LIME. Esta actividad funciona como demostración práctica de la técnica antes de realizar la evaluación formal.

## 3. Actividad de reto: selección de los 10 fragmentos nuevos

De acuerdo con las instrucciones de `Actividad_Taller_01.md`, se seleccionaron 10 fragmentos nuevos e independientes del conjunto utilizado para entrenar el modelo:

- 5 fragmentos vulnerables;
- 5 fragmentos seguros;
- varios lenguajes y tipos de vulnerabilidad;
- justificación técnica para cada etiqueta.

Los fragmentos vulnerables fueron:

1. SQL Injection mediante un f-string en Python.
2. XSS mediante `innerHTML` en JavaScript.
3. Command Injection mediante `shell_exec` en PHP.
4. Path Traversal en Java.
5. Deserialización insegura mediante `pickle.loads` en Python.

Los fragmentos seguros fueron:

6. Consulta con ORM de Django.
7. Salida escapada con `htmlspecialchars` en PHP.
8. Ejecución con `execFile` sin shell en JavaScript.
9. Ruta normalizada y validada con Java NIO.
10. Carga YAML mediante `yaml.safe_load` en Python.

Estos diez fragmentos son la muestra oficial de evaluación. Los mismos casos se utilizaron con el modelo original y con el modelo mejorado para permitir una comparación válida.

## 4. Evaluación de los 10 fragmentos con el modelo original

| N.º | Tipo | Real | Predicción | P(seguro) | P(vulnerable) | Resultado |
|---:|---|---|---|---:|---:|---|
| 1 | SQL Injection | vulnerable | seguro | 0.8016 | 0.1984 | Incorrecto |
| 2 | XSS | vulnerable | vulnerable | 0.2418 | 0.7582 | Correcto |
| 3 | Command Injection | vulnerable | vulnerable | 0.1901 | 0.8099 | Correcto |
| 4 | Path Traversal | vulnerable | seguro | 0.8617 | 0.1383 | Incorrecto |
| 5 | Deserialización insegura | vulnerable | seguro | 0.9024 | 0.0976 | Incorrecto |
| 6 | ORM | seguro | seguro | 0.8104 | 0.1896 | Correcto |
| 7 | `htmlspecialchars` | seguro | vulnerable | 0.1327 | 0.8673 | Incorrecto |
| 8 | `execFile` | seguro | vulnerable | 0.0527 | 0.9473 | Incorrecto |
| 9 | Ruta normalizada | seguro | seguro | 0.9408 | 0.0592 | Correcto |
| 10 | `yaml.safe_load` | seguro | seguro | 0.8173 | 0.1827 | Correcto |

El modelo original obtuvo 5 aciertos de 10, equivalentes al 50 % de accuracy. Su recall para vulnerabilidades fue 40 %.

## 5. Análisis de errores del modelo original

Se identificaron tres falsos negativos: SQL Injection, Path Traversal y deserialización insegura. Esto es especialmente grave porque el modelo clasificó código vulnerable como seguro.

También se identificaron dos falsos positivos: el uso seguro de `htmlspecialchars` y `execFile`.

Las causas principales fueron:

1. Uso de `Preprocessed Tokens` en lugar de código fuente.
2. Fuga de información mediante comentarios que identificaban la clase.
3. Duplicación de solo 10 fragmentos vulnerables únicos.
4. Cobertura limitada a SQL Injection y XSS.
5. Asociación incorrecta entre palabras como `cursor`, `SELECT` y la clase segura.
6. Dependencia superficial de comillas simples y del formato del código.

## 6. Mejora implementada

Se implementaron las siguientes mejoras:

1. Uso de `Code Snippet`, es decir, código fuente real.
2. Eliminación de las marcas `safe_example` y `vulnerable_example`.
3. Eliminación de duplicados.
4. Inclusión de otros tipos de vulnerabilidad.
5. Combinación de TF-IDF de palabras y TF-IDF de caracteres.
6. Regresión Logística con `C=10` y `class_weight="balanced"`.

El dataset mejorado quedó compuesto por 30 ejemplos únicos: 20 vulnerables y 10 seguros. La validación cruzada obtuvo un F1-macro aproximado de `0.432 ± 0.100`, por lo que la mejora no elimina las limitaciones del conjunto de datos.

## 7. Evaluación de los mismos 10 fragmentos con el modelo mejorado

| N.º | Tipo | Real | Predicción | P(seguro) | P(vulnerable) | Resultado |
|---:|---|---|---|---:|---:|---|
| 1 | SQL Injection | vulnerable | vulnerable | 0.2627 | 0.7373 | Correcto |
| 2 | XSS | vulnerable | vulnerable | 0.1614 | 0.8386 | Correcto |
| 3 | Command Injection | vulnerable | vulnerable | 0.3693 | 0.6307 | Correcto |
| 4 | Path Traversal | vulnerable | vulnerable | 0.2780 | 0.7220 | Correcto |
| 5 | Deserialización insegura | vulnerable | vulnerable | 0.1959 | 0.8041 | Correcto |
| 6 | ORM | seguro | vulnerable | 0.2840 | 0.7160 | Incorrecto |
| 7 | `htmlspecialchars` | seguro | vulnerable | 0.3304 | 0.6696 | Incorrecto |
| 8 | `execFile` | seguro | seguro | 0.5155 | 0.4845 | Correcto |
| 9 | Ruta normalizada | seguro | seguro | 0.5472 | 0.4528 | Correcto |
| 10 | `yaml.safe_load` | seguro | vulnerable | 0.4095 | 0.5905 | Incorrecto |

El modelo mejorado obtuvo 7 aciertos de 10, equivalentes al 70 % de accuracy. Su recall para vulnerabilidades aumentó a 100 % y no produjo falsos negativos en esta muestra.

## 8. Comparación antes y después

| Métrica | Modelo original | Modelo mejorado |
|---|---:|---:|
| Accuracy en los 10 fragmentos | 50 % | 70 % |
| Recall de vulnerabilidades | 40 % | 100 % |
| Falsos negativos | 3 | 0 |
| Falsos positivos | 2 | 3 |

La mejora fue positiva para detectar vulnerabilidades, pero aumentó los falsos positivos. El modelo mejorado reconoce mejor fuentes y sumideros peligrosos, aunque todavía no identifica correctamente varias mitigaciones que no aparecían en el entrenamiento.

## 9. Explicabilidad con LIME sobre tres vulnerabilidades

### 9.1 SQL Injection

Los tokens con mayor influencia hacia `vulnerable` fueron `request`, `args`, `SELECT`, `customer_id`, `f` y `WHERE`.

La explicación coincide parcialmente con el riesgo real. LIME identifica la entrada del usuario y algunos elementos SQL, pero no comprende completamente que el problema está en interpolar `request.args['id']` dentro del f-string.

### 9.2 Command Injection

Los tokens principales fueron `shell_exec`, `$_GET`, `$out` y `host`.

Esta explicación es técnicamente razonable porque identifica tanto el sumidero peligroso (`shell_exec`) como la entrada externa (`$_GET`). Sin embargo, no representa completamente la relación entre ambos mediante la concatenación de cadenas.

### 9.3 Deserialización insegura

Los tokens principales fueron `request`, `get`, `loads` y `pickle`.

La explicación coincide con el riesgo porque `pickle.loads` procesa datos controlados por el usuario. No obstante, el peso de `request` fue mayor que el de `pickle`, lo que revela que el modelo todavía depende demasiado de palabras asociadas con entrada externa.

## 10. Falsos positivos del modelo mejorado

El modelo mejorado marcó como vulnerables tres fragmentos seguros:

- consulta con ORM;
- salida escapada con `htmlspecialchars`;
- carga YAML con `safe_load`.

En estos casos, tokens como `request`, `args` y `$_GET` impulsaron la predicción hacia `vulnerable`, mientras que las mitigaciones específicas tuvieron poco peso. Esto demuestra que el modelo detecta la presencia de entrada externa, pero no comprende suficientemente la defensa aplicada.

## 11. Prueba de sensibilidad del modelo original

La prueba con `execFile` mostró que el modelo original producía una probabilidad de vulnerabilidad de 0.9473 con comillas, pero solo 0.0951 al eliminarlas.

Esto indica que la predicción dependía más de la forma sintáctica y de las comillas que del significado de `execFile`. Por esta razón, LIME no explicó completamente ese falso positivo.

## 12. Respuestas a las preguntas guía

- **Vulnerabilidad más fácil de detectar:** XSS y Command Injection.
- **Fragmentos que confundieron al modelo:** SQL Injection con f-string, Path Traversal, `pickle`, ORM, `htmlspecialchars` y `safe_load`.
- **Tokens influyentes:** `request`, `args`, `$_GET`, `shell_exec`, `pickle`, `loads` e `innerHTML`.
- **Razonabilidad de LIME:** parcial; identifica fuentes y sumideros, pero no siempre comprende la relación entre ellos ni las mitigaciones.
- **Riesgos sin revisión humana:** falsos negativos, falsa sensación de seguridad, fatiga por falsos positivos y facilidad de evasión mediante cambios de nombres o formato.
- **Mejoras futuras:** utilizar datasets reales con pares vulnerable/corregido, separar entrenamiento y prueba por proyecto, ampliar las vulnerabilidades y combinar el modelo con Semgrep, Bandit o CodeQL.

## 13. Conclusiones

El trabajo cumple con la selección de 10 fragmentos nuevos, su etiquetado, evaluación, interpretación con LIME, análisis de errores y mejora del modelo.

La comparación correcta se realiza sobre los mismos 10 fragmentos oficiales: primero con el modelo original y después con el modelo mejorado. Las pruebas de la Actividad 7 y las demostraciones de la Actividad 8 son actividades exploratorias adicionales y no deben confundirse con esa muestra formal.

El modelo mejorado aumentó la accuracy de 50 % a 70 % y elevó el recall de vulnerabilidades de 40 % a 100 %. Aun así, el dataset es pequeño y el enfoque TF-IDF no comprende el flujo de datos ni el contexto semántico del programa.

Por tanto, el sistema es útil con fines educativos y como herramienta de priorización, pero no debe reemplazar la revisión humana, las pruebas de seguridad ni el análisis estático especializado.

## 14. Metodología técnica

### 14.1 Representación de los datos

El código se representa como texto y se transforma mediante TF-IDF. La clase positiva es `vulnerable`, por lo que el recall de esta clase es especialmente importante: un falso negativo significa declarar seguro un fragmento vulnerable.

El modelo original utilizó `Preprocessed Tokens`, mientras que la mejora utilizó `Code Snippet`, es decir, el código fuente real.

### 14.2 Entrenamiento y evaluación

El modelo original combina un vectorizador TF-IDF de palabras con Regresión Logística. La predicción se obtiene con un umbral de 0.5 para la probabilidad de la clase `vulnerable`.

Los mismos 10 fragmentos externos se evaluaron con ambos modelos. Esto permite atribuir los cambios al modelo y no a una muestra de prueba diferente.

### 14.3 Explicabilidad

LIME genera perturbaciones del texto y observa cómo cambia la probabilidad de la predicción. Los pesos positivos favorecen la clase `vulnerable` y los negativos la clase `seguro`. La explicación es local y no constituye una regla general de seguridad.

## 15. Resultados detallados

En el modelo original, los casos 1, 4 y 5 fueron falsos negativos, con probabilidades de vulnerabilidad de 0.1984, 0.1383 y 0.0976. Los casos 7 y 8 fueron falsos positivos, con probabilidades de 0.8673 y 0.9473.

En el modelo mejorado, los cinco vulnerables fueron detectados correctamente. Los falsos positivos fueron el ORM, `htmlspecialchars` y `yaml.safe_load`, con probabilidades de vulnerabilidad de 0.7160, 0.6696 y 0.5905.

## 16. Figuras recomendadas

Las figuras deben tomarse de las salidas del notebook actualizado y colocarse en estos puntos:

1. **Distribución de clases del dataset:** después de la exploración inicial.
2. **Matriz de confusión del modelo original:** después de la evaluación inicial.
3. **Comparación de probabilidades original/mejorado:** después de la comparación de modelos. Es la figura principal del informe.
4. **LIME de SQL Injection:** junto con la primera explicación LIME.
5. **LIME de Command Injection:** junto con la segunda explicación LIME.
6. **LIME de deserialización insegura:** junto con la tercera explicación LIME.
7. **Prueba de sensibilidad de comillas:** en el análisis del falso positivo de `execFile`.

Cada figura debe incluir número, título y una interpretación breve. No es necesario insertar todos los gráficos del notebook; deben priorizarse los que muestran datos, desempeño, comparación y explicabilidad.

## 17. Discusión técnica

El modelo mejorado aumentó el recall de vulnerabilidades de 40 % a 100 % y eliminó los tres falsos negativos de la muestra. Sin embargo, no reconoce suficientemente las mitigaciones representadas por APIs nuevas, por lo que produce falsos positivos en el ORM, `htmlspecialchars` y `yaml.safe_load`.

La validación cruzada del dataset mejorado produce un F1-macro aproximado de `0.432 ± 0.100`, inferior al resultado de 7/10 obtenido en los fragmentos nuevos. Esto indica que la mejora corrige problemas metodológicos y mejora el comportamiento en esta muestra, pero no demuestra que el detector esté listo para producción.

En un entorno real, el modelo debería combinarse con análisis estático y revisión humana. TF-IDF identifica asociaciones textuales, mientras que herramientas de análisis de flujo pueden verificar la relación entre fuente, validación, mitigación y sumidero.
