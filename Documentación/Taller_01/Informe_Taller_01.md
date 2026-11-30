# Informe — Actividad de reto: detector explicable de código vulnerable

**Notebook de soporte:** `Taller_01_Actividad_Reto.ipynb` (copia del notebook base con la sección *Actividad de reto* añadida y ejecutada).
**Dataset:** `code_vulnerabilities.csv` (Kaggle `ziya07/code-vulnerabilities-dataset`) + ejemplos sintéticos del notebook.

---

## 1. Fragmentos seleccionados y etiquetado manual

Se escribieron 10 fragmentos nuevos en 4 lenguajes. Ninguno aparece en el dataset de entrenamiento. Cada fragmento seguro (6–10) mitiga la misma vulnerabilidad que su par (1–5), pero con **otra API o librería** y, en dos casos, en otro lenguaje: ORM en lugar de SQL a mano, `htmlspecialchars` en PHP para el XSS, `execFile` de Node.js para el comando, `Path.normalize()` de Java NIO para la ruta y `yaml.safe_load` para la deserialización. Así se comprueba si el modelo reconoce una mitigación que no vio al entrenar, y no solo si recuerda las plantillas seguras.

| N.º | Tipo | Lenguaje | Código | Etiqueta | Justificación |
|---:|---|---|---|---|---|
| 1 | SQL Injection | Python | ``cursor.execute(f"SELECT * FROM orders WHERE customer_id = {request.args['id']}")`` | vulnerable | La entrada se interpola en el SQL; `1 OR 1=1` altera la consulta. |
| 2 | XSS | JavaScript | ``commentBox.innerHTML = '<p>' + params.get('comment') + '</p>';`` | vulnerable | Inserta entrada del usuario como HTML sin escapar. |
| 3 | Command Injection | PHP | ``$out = shell_exec("ping -c 4 " . $_GET['host']);`` | vulnerable | `host=8.8.8.8;rm -rf /` ejecuta comandos arbitrarios. |
| 4 | Path Traversal | Java | ``File report = new File("/srv/reports/" + request.getParameter("name")); …`` | vulnerable | `name=../../etc/passwd` lee archivos fuera del directorio. |
| 5 | Deserialización insegura | Python | ``session = pickle.loads(base64.b64decode(request.cookies.get('session')))`` | vulnerable | `pickle` ejecuta código al deserializar: RCE con una cookie manipulada. |
| 6 | Consulta con ORM | Python | ``orders = Order.objects.filter(customer_id=int(request.args['id']))`` | seguro | El ORM genera una consulta parametrizada y el valor se convierte a `int`. |
| 7 | Salida escapada | PHP | ``echo '<p>' . htmlspecialchars($_GET['comment'], ENT_QUOTES, 'UTF-8') . '</p>';`` | seguro | `htmlspecialchars` convierte `< > " ' &` en entidades; no se ejecutan etiquetas. |
| 8 | Comando con `execFile` | JavaScript | ``execFile('ping', ['-c', '4', host], { timeout: 10000 }, callback);`` | seguro | Ejecuta el binario con argumentos en arreglo, sin shell; `;` y `\|` no se interpretan. |
| 9 | Ruta normalizada | Java | ``Path p = BASE.resolve(request.getParameter("name")).normalize(); if (!p.startsWith(BASE)) throw new SecurityException(…);`` | seguro | `normalize()` elimina `../` y `startsWith(BASE)` rechaza rutas fuera del directorio base. |
| 10 | Carga YAML segura | Python | ``config = yaml.safe_load(request.files['config'].read())`` | seguro | `safe_load` solo construye tipos básicos; no instancia objetos ni ejecuta código. |

## 2. Evaluación con el modelo del notebook

### 2.1 Modelo original (TF-IDF de palabras + Regresión Logística)

| N.º | Tipo de fragmento | Etiqueta real | Predicción | Prob. seguro | Prob. vulnerable | ¿Correcto? |
|---:|---|---|---|---:|---:|---|
| 1 | SQL Injection | vulnerable | seguro | 0.8016 | 0.1984 | **No** |
| 2 | XSS | vulnerable | vulnerable | 0.2418 | 0.7582 | Sí |
| 3 | Command Injection | vulnerable | vulnerable | 0.1901 | 0.8099 | Sí |
| 4 | Path Traversal | vulnerable | seguro | 0.8617 | 0.1383 | **No** |
| 5 | Deserialización insegura | vulnerable | seguro | 0.9024 | 0.0976 | **No** |
| 6 | Consulta con ORM | seguro | seguro | 0.8104 | 0.1896 | Sí |
| 7 | Salida escapada (`htmlspecialchars`) | seguro | vulnerable | 0.1327 | 0.8673 | **No** |
| 8 | Comando con `execFile` | seguro | vulnerable | 0.0527 | 0.9473 | **No** |
| 9 | Ruta normalizada | seguro | seguro | 0.9408 | 0.0592 | Sí |
| 10 | Carga YAML segura | seguro | seguro | 0.8173 | 0.1827 | Sí |

**Aciertos: 5/10 (50 %).** Recall de `vulnerable` = 0.40; precision de `vulnerable` = 0.50; recall de `seguro` = 0.60.

Aunque en el notebook este modelo obtiene **accuracy = 1.0** en su conjunto de prueba, con código nuevo detecta solo 2 de 5 vulnerabilidades y además marca como vulnerables 2 de los 5 fragmentos seguros. En la práctica, su resultado equivale a lanzar una moneda.

### 2.2 Modelo mejorado (ver sección 5)

| N.º | Tipo de fragmento | Etiqueta real | Predicción | Prob. seguro | Prob. vulnerable | ¿Correcto? |
|---:|---|---|---|---:|---:|---|
| 1 | SQL Injection | vulnerable | vulnerable | 0.2627 | 0.7373 | Sí |
| 2 | XSS | vulnerable | vulnerable | 0.1614 | 0.8386 | Sí |
| 3 | Command Injection | vulnerable | vulnerable | 0.3693 | 0.6307 | Sí |
| 4 | Path Traversal | vulnerable | vulnerable | 0.2780 | 0.7220 | Sí |
| 5 | Deserialización insegura | vulnerable | vulnerable | 0.1959 | 0.8041 | Sí |
| 6 | Consulta con ORM | seguro | vulnerable | 0.2840 | 0.7160 | **No** |
| 7 | Salida escapada (`htmlspecialchars`) | seguro | vulnerable | 0.3304 | 0.6696 | **No** |
| 8 | Comando con `execFile` | seguro | seguro | 0.5155 | 0.4845 | Sí |
| 9 | Ruta normalizada | seguro | seguro | 0.5472 | 0.4528 | Sí |
| 10 | Carga YAML segura | seguro | vulnerable | 0.4095 | 0.5905 | **No** |

**Aciertos: 7/10 (70 %).** Recall de `vulnerable` = 1.00; precision de `vulnerable` = 0.625; recall de `seguro` = 0.40.

## 3. Explicabilidad con LIME

Se explicaron 3 fragmentos vulnerables que el modelo mejorado clasificó como `vulnerable`. El modelo original solo predijo `vulnerable` en dos casos, así que no alcanzaba para tres. LIME se configuró con `random_state=42` y 3000 muestras, y los tokens se separan también por símbolos de código. Un peso positivo empuja hacia `vulnerable`.

### 3.1 Fragmento 1 — SQL Injection (P(vulnerable) = 0.74)

| Token | Peso |
|---|---:|
| `cursor` | −0.143 |
| `request` | **+0.127** |
| `execute` | −0.075 |
| `args` | **+0.067** |
| `SELECT` | +0.038 |
| `customer_id` | +0.037 |
| `f` | +0.022 |
| `WHERE` | +0.020 |

- **Tokens hacia `vulnerable`:** `request` y `args`, que indican entrada del usuario, más `SELECT`/`WHERE` y el prefijo `f` del f-string.
- **¿Coincide con el riesgo real?** En parte. El riesgo está en que `request.args` llega dentro del SQL a través del f-string, y LIME sí marca esos dos elementos (fuente y `f`). Pero `cursor` y `execute`, que son el sumidero, *restan*, porque en el entrenamiento aparecen sobre todo en las consultas parametrizadas seguras.
- **¿Vulnerabilidad real o palabras sospechosas?** Más bien palabras sospechosas. El modelo no ve la relación entre `{request.args['id']}` y la consulta: reaccionó a `request`.
- **Revisión manual:** la interpolación `{...}` dentro de la cadena SQL y el origen de `request.args['id']`.

### 3.2 Fragmento 3 — Command Injection en PHP (P(vulnerable) = 0.63)

| Token | Peso |
|---|---:|
| `shell_exec` | **+0.070** |
| `$_GET` | **+0.020** |
| `$out` | +0.014 |
| `host` | +0.006 |
| `ping` | −0.003 |

- **Tokens hacia `vulnerable`:** `shell_exec`, que es el sumidero, y `$_GET`, que es la fuente.
- **¿Coincide con el riesgo real?** Sí. Es la explicación técnicamente más razonable de las tres: señala la función peligrosa y la entrada no confiable. `$out` aporta un peso pequeño y espurio.
- **¿Vulnerabilidad real o palabras sospechosas?** Detecta los ingredientes correctos, pero no la concatenación `.` que los une. Probablemente daría una predicción parecida si `$_GET['host']` estuviera protegido con `escapeshellarg()`, porque ese caso seguro nunca se vio en el entrenamiento. Además la confianza es baja (0.63): ni `shell_exec` ni PHP aparecen en el entrenamiento, así que la señal viene de coincidencias parciales de caracteres con ejemplos como `shell=True`.
- **Revisión manual:** la concatenación `"ping -c 4 " . $_GET['host']` y la ausencia de `escapeshellarg`/validación de IP.

### 3.3 Fragmento 5 — Deserialización insegura (P(vulnerable) = 0.80)

| Token | Peso |
|---|---:|
| `request` | **+0.141** |
| `get` | **+0.084** |
| `loads` | **+0.069** |
| `session` | −0.063 |
| `pickle` | **+0.059** |
| `b64decode` | −0.011 |
| `base64` | −0.010 |
| `cookies` | +0.007 |

- **Tokens hacia `vulnerable`:** `request`, `get`, `loads` y `pickle`.
- **¿Coincide con el riesgo real?** En parte. `pickle` + `loads` sobre datos de `request.cookies` es exactamente el riesgo, pero `request` pesa más que `pickle`, cuando el peligro real es `pickle`. `cookies`, que es la fuente concreta, apenas cuenta.
- **¿Vulnerabilidad real o palabras sospechosas?** Los falsos positivos de la sección 3.4 lo confirman: el modelo depende de `request` más que de `pickle`. Con `yaml.safe_load(request…)` también se inclina hacia `vulnerable` solo por `request` (+0.227).
- **Revisión manual:** el uso de `pickle.loads` sobre cualquier dato externo. Debería sustituirse por JSON o por datos firmados (HMAC).

### 3.4 LIME complementario (casos de error)

**Falsos positivos del modelo mejorado.** Los tres siguen el mismo patrón: la *fuente* de entrada empuja hacia `vulnerable` y la *mitigación* casi no cuenta.

| Fragmento | P(vuln) | Hacia `vulnerable` | Mitigación (peso) |
|---|---:|---|---|
| 6 — ORM | 0.716 | `request` +0.231, `args` +0.103, `customer_id` +0.033 | `filter` −0.010, `int` −0.005 |
| 7 — `htmlspecialchars` | 0.670 | `$_GET` +0.040 | `htmlspecialchars` **+0.011** (empuja hacia el lado equivocado) |
| 10 — `yaml.safe_load` | 0.590 | `request` +0.227, `read` +0.045 | `safe_load` −0.054 |

El modelo aprendió que la presencia de `request` o `$_GET` indica vulnerabilidad. Como nunca vio `int()`, `htmlspecialchars` ni `safe_load` en la clase segura, no puede usarlos para compensar. En el caso de `htmlspecialchars` incluso suma hacia `vulnerable`, porque sus n-gramas de caracteres se parecen a `html` e `innerHTML`.

**Falso positivo del modelo original (fragmento 8, `execFile`, P = 0.947).** Aquí LIME **no explica nada**: todas las palabras pesan menos de 0.004. El explicador separa el texto por símbolos, y lo que decide esta predicción son justamente los símbolos. Para comprobarlo se agregó al notebook una prueba de sensibilidad:

| Variante del fragmento | P(vulnerable), modelo original |
|---|---:|
| `execFile('ping', ['-c', '4', host], { timeout: 10000 }, callback);` | 0.947 |
| sin comillas simples | **0.095** |
| sin corchetes (con comillas) | 0.956 |
| `echo '<p>' . htmlspecialchars($_GET['comment'], …) . '</p>';` (fragmento 7) | 0.867 |
| fragmento 7 sin comillas simples | **0.262** |

Las **comillas simples** explican los dos falsos positivos del original. Los ejemplos vulnerables con los que se entrenó tienen formato de lista de Python (`["cursor.execute('SELECT", '*', 'FROM', …]`), lleno de `'`, mientras que los seguros sintéticos casi no tienen comillas sueltas. Para el modelo, cualquier fragmento con muchas cadenas entre comillas simples parece vulnerable.

**Falso negativo del modelo original (fragmento 1).** Todos los tokens con peso relevante empujan hacia `seguro` (`id` −0.159, `cursor` −0.100, `SELECT` −0.094, `FROM` −0.094). Ese modelo asocia el vocabulario SQL con la clase segura (ver sección 4).

## 4. Análisis de errores

| Modelo | Falsos positivos | Falsos negativos |
|---|---|---|
| Original | 2 (n.º 7 `htmlspecialchars`, n.º 8 `execFile`) | 3 (n.º 1 SQLi, n.º 4 Path Traversal, n.º 5 pickle) |
| Mejorado | 3 (n.º 6 ORM, n.º 7 `htmlspecialchars`, n.º 10 `yaml.safe_load`) | 0 |

**Causas de los errores del modelo original.** Se identificaron revisando el notebook (celda *Diagnóstico*) y con la prueba de sensibilidad:

1. **Se entrenó con la columna equivocada.** La heurística `guess_code_column` eligió `Preprocessed Tokens`, que contiene texto como `["cursor.execute('SELECT", '*', 'FROM', …]`, en lugar de `Code Snippet`. Los ejemplos vulnerables tienen formato de lista de Python y los seguros formato de código: el modelo aprende a distinguir **formatos**, no vulnerabilidades.
2. **Fuga de información.** Cada ejemplo seguro termina en `# safe_example_N`. Ese token solo existe en una clase, y eso explica el accuracy de 1.0 en el conjunto de prueba, que es engañoso.
3. **Poca variedad.** El CSV tiene 1000 filas pero solo **10 fragmentos únicos**, y solo de SQLi y XSS. Path Traversal y deserialización nunca se vieron, de ahí los FN n.º 4 y 5.
4. **Patrones superficiales e invertidos.** Los seguros sintéticos contienen `cursor.execute('SELECT … ?')` en texto plano, de modo que `cursor`, `SELECT` y `FROM` empujan hacia `seguro`. Una SQLi escrita con f-string (n.º 1) cae del lado seguro.
5. **Las comillas simples como atajo.** Es consecuencia directa del punto 1 y la causa de los dos falsos positivos: `execFile` y `htmlspecialchars` tienen muchas cadenas entre `'…'`, igual que la lista de tokens de los vulnerables. Sin comillas, sus probabilidades bajan de 0.95 a 0.10 y de 0.87 a 0.26.

**Causa de los falsos positivos del modelo mejorado.** El modelo detecta fuentes de entrada, pero no reconoce mitigaciones que nunca vio. Sus 10 ejemplos seguros solo cubren consultas con `?`, `textContent`, `sanitize`, `DOMPurify`, `subprocess.run([...])`, `basename`, `bcrypt` y `has_permission`. El ORM, `htmlspecialchars` y `safe_load` le resultan desconocidos, así que solo le queda la señal de `request`/`$_GET`. Los dos seguros que sí acertó (`execFile` y `Path.normalize()`) quedaron muy cerca del umbral (0.48 y 0.45).

## 5. Propuesta de mejora (implementada)

| # | Cambio | Motivo |
|---|---|---|
| 1 | Usar `Code Snippet` (código real) en vez de `Preprocessed Tokens` | Eliminar el sesgo de formato entre clases. |
| 2 | Eliminar el comentario `# safe_example_N` / `# vulnerable_example_N` | Quitar la fuga de información. |
| 3 | Deduplicar ejemplos | Evitar que el mismo fragmento esté en train y test. |
| 4 | Agregar las plantillas vulnerables del notebook (command injection, path traversal, pickle, eval, md5, control de acceso) | Cubrir más tipos de vulnerabilidad, no solo SQLi/XSS. |
| 5 | Combinar TF-IDF de palabras (1–2 gramas) con TF-IDF de **caracteres** (`char_wb`, 2–5 gramas) | Generalizar entre lenguajes y variantes (`shell_exec` ≈ `shell=True`, `$_GET` ≈ `get`). |
| 6 | Regresión Logística con `C=10` y `class_weight="balanced"` | Con solo 30 ejemplos únicos, la regularización por defecto deja todas las probabilidades cerca de 0.5. |

**Resultado:** en los fragmentos nuevos, el recall de `vulnerable` pasa de 0.40 a 1.00 y el accuracy de 50 % a 70 %. El costo está en la precision: 3 de los 5 fragmentos seguros se marcan como vulnerables.

**Advertencia honesta:** la validación cruzada del modelo mejorado sobre sus 30 ejemplos únicos da un **F1-macro ≈ 0.43 ± 0.10**. Esa cifra es baja, pero es una estimación más realista que el 1.0 del notebook original. El 7/10 sobre solo 10 fragmentos no es estadísticamente concluyente. La mejora corrige errores metodológicos y elimina los falsos negativos, que son el error más grave en seguridad, pero el cuello de botella sigue siendo el dataset: sin ejemplos seguros variados, el modelo no aprende a reconocer una mitigación.

**Mejoras siguientes recomendadas:**

- **Datos reales:** usar datasets con pares vulnerable/corregido (Big-Vul, CVEfixes, Juliet Test Suite) que incluyan mitigaciones variadas (ORM, escape de salida, listas de argumentos, cargadores seguros) y separar train/test por proyecto para evitar fugas.
- **Normalizar el formato** de ambas clases (literales de cadena, comillas) para que el modelo no use la sintaxis como atajo.
- **Representación semántica:** usar modelos de código preentrenados (CodeBERT, UniXcoder) o representaciones del AST y del flujo de datos, en lugar de bolsa de tokens.
- **Modelo híbrido:** combinar el clasificador con análisis estático (Semgrep, Bandit, CodeQL), que rastrea el flujo fuente→sumidero. El modelo serviría para priorizar y el analizador estático para confirmar.
- **Separar por tipo de vulnerabilidad (CWE)** para medir el desempeño por categoría.

## 6. Respuestas a las preguntas guía

- **¿Qué vulnerabilidad fue más fácil de detectar?** XSS con `innerHTML` y Command Injection: ambos modelos los detectaron. XSS tiene la mayor confianza (0.76 y 0.84) porque es uno de los dos tipos presentes en Kaggle.
- **¿Qué fragmentos confundieron al modelo?** Al original lo confundieron la SQLi con f-string, Path Traversal y pickle (falsos negativos), y `execFile` y `htmlspecialchars` (falsos positivos). Al mejorado lo confundieron el ORM, `htmlspecialchars` y `yaml.safe_load`. `execFile` (0.48) y `Path.normalize()` (0.45) los clasificó bien, pero quedaron casi en el umbral.
- **¿Qué tokens llevaron a predecir `vulnerable`?** Las fuentes de entrada (`request`, `args`, `$_GET`, `get`) y los sumideros (`shell_exec`, `pickle`, `loads`, `innerHTML`). En el modelo original también pesan las comillas simples, que LIME no muestra.
- **¿Fueron razonables las explicaciones de LIME?** Parcialmente. Señalan fuentes y sumideros plausibles, pero muestran que el modelo no ve la relación entre ambos ni reconoce mitigaciones (`safe_load`, `int` y `htmlspecialchars` casi no pesan). En el falso positivo de `execFile`, LIME no explicó nada, porque la decisión dependía de símbolos que su tokenización descarta. Fue más útil para encontrar los defectos del modelo que para justificar sus aciertos, y no reemplaza una prueba de sensibilidad.
- **¿Qué riesgos tiene usarlo sin revisión humana?** Los falsos negativos dan una falsa sensación de seguridad: el modelo original dejó pasar 3 de 5 vulnerabilidades, incluida una RCE con pickle. Los falsos positivos generan fatiga de alertas y penalizan justamente al código que aplica bien las defensas (`htmlspecialchars`, `safe_load`). Además, un atacante podría evadirlo renombrando variables (por ejemplo, evitando la palabra `request`) o cambiando el estilo de las comillas.
- **¿Cómo mejorar el dataset?** Con código real, con ambas clases de la misma fuente y en el mismo formato, pares vulnerable/corregido con mitigaciones variadas, más tipos de CWE y lenguajes, sin duplicados ni marcas que delaten la clase, y con separación train/test por proyecto.

## 7. Conclusión

El enfoque TF-IDF + clasificador + LIME es útil como herramienta **educativa y de priorización**. Es rápido, interpretable y, con datos limpios, reconoce fuentes y sumideros típicos. Sus limitaciones también quedaron claras:

1. Evalúa texto, no semántica. No sabe si la entrada está validada ni si `json` es distinto de `pickle`.
2. Su calidad depende por completo del dataset. El accuracy de 1.0 del notebook escondía un modelo que detectaba solo 40 % de las vulnerabilidades nuevas y que, frente a código seguro con APIs desconocidas, acertaba la mitad de las veces.
3. LIME sirve sobre todo para auditar el modelo: permitió descubrir el uso de la columna equivocada y los atajos aprendidos. También tiene puntos ciegos: no detectó el atajo de las comillas, que solo apareció con una prueba de sensibilidad.

Un detector así no debe reemplazar la revisión humana, las pruebas de seguridad ni las herramientas de análisis estático y dinámico. Su lugar es como un filtro previo cuyos resultados siempre revisa una persona.
