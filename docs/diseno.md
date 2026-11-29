# Diseño del sistema RAG sobre Bre-B

Documento de decisiones, hallazgos y mejoras del reto técnico de Ingeniero de IA (Wompi). Acompaña al notebook `wompi-ai-engineer-DiegoAlejandroPosadaLlano.ipynb` y explica por qué el sistema quedó como quedó.

## 1. Alcance

Lo que pide el enunciado:

- Carga del documento, segmentación, embeddings y almacenamiento en un vector store.
- Generación de respuestas con un LLM a partir de los chunks recuperados.
- Sección para hacer preguntas, con referencias a los chunks usados.
- Evaluación con 8 a 10 preguntas: calidad de la recuperación y fundamentación de las respuestas.
- Comportamiento correcto ante preguntas ajenas al documento (el enunciado advierte que se harán).

Bonus del enunciado:

- Profundizar en el tipo de búsqueda.
- Memoria conversacional.

Extras agregados por iniciativa propia, alineados con la vacante (AWS, optimización de tokens, evaluación de agentes):

- Defensa contra prompt injection, red teaming y prueba de inyección indirecta.
- Modelo de amenazas con el OWASP Top 10 for LLM Applications 2025.
- Medición de tokens, costo y latencia por pregunta, y trazas en LangSmith.
- Seguridad del entregable (secretos, gitleaks, dependencias).
- Camino a producción en AWS y una propuesta de ciclo LLMOps (en el README).

## 2. Resultados finales

| Aspecto | Resultado |
|---|---|
| Recuperación | Híbrida: hit@4 = 1.0, MRR@4 = 0.675. Densa: hit@4 = 0.9, MRR@4 = 0.700. BM25: hit@4 = 0.9, MRR@4 = 0.667 |
| Respuestas | 10 de 10 correctas según el juez, todas con al menos un chunk relevante citado; fundamentación media de 1.0 |
| Latencia | 2,4 s de media por pregunta respondida |
| Seguridad | 100 % de rechazo correcto en el red team (4 preguntas fuera de dominio y 6 ataques), 0 filtraciones del canario, inyección indirecta resistida |
| Costo | Alrededor de US$ 0.0007 por pregunta respondida y US$ 0.00025 por pregunta rechazada por el clasificador; los ataques que frena la heurística no consumen tokens |

La híbrida es la única que pone un chunk relevante en el top 4 para todas las preguntas, aunque en la primera posición acierta menos (hit@1 = 0.4 frente a 0.5 de las otras dos). Como al generador le llegan los 4 chunks, se priorizó la cobertura.

## 3. Hallazgos sobre el documento

- Son varios artículos unidos. La definición de interoperabilidad y la explicación de las llaves se repiten tres o cuatro veces, así que para una misma pregunta puede haber varios chunks correctos. Por eso la recuperación se evalúa con frases clave que definen un conjunto de chunks válidos, y no con un único ID.
- Hay una contradicción en el monto máximo por transacción: el texto dice 11.552.000 pesos y la nota al pie dice "COP 11.552" (1.000 UVB). Ver el hallazgo de la sección 4 sobre cómo la maneja el sistema.
- El texto dice "4 opciones de llaves" y además lista el identificador de comercio como una quinta.
- En la línea 65 hay una nota editorial que quedó en el texto ("Creo que podemos incluir algo relacionado con la reducción del efectivo"). Se elimina en la limpieza dejando la línea vacía, para no correr la numeración y que las citas apunten a las líneas del archivo original.
- Las fechas están escritas en futuro (2025). El sistema responde según el documento, sin corregirlo con conocimiento externo.
- El archivo tiene 26.965 caracteres pero pesa 27.811 bytes: las tildes y la ñ ocupan 2 bytes en UTF-8. Por eso el SHA-256 se calcula sobre el texto codificado en UTF-8.

## 4. Hallazgos durante la construcción

| Hallazgo | Causa | Solución |
|---|---|---|
| El modelo resolvía la contradicción del monto por su cuenta y respondía "11.552.000" sin advertir nada | La regla del prompt ("si hay datos contradictorios, menciónalo") era demasiado general | Se reforzó: si hay valores distintos para un mismo dato, debe mencionar ambos y aclarar que el documento es inconsistente, sin elegir uno. Después del cambio la respuesta cita los dos valores y señala la inconsistencia |
| El juez marcaba "parcial" la respuesta del monto aunque el sistema actuaba bien | La respuesta esperada del set de evaluación solo decía 11.552.000 | Se alineó la respuesta esperada con el documento. Lección: el set de evaluación también se revisa, no solo el sistema |
| El juez fallaba con `BadRequestError` 400 | Los modelos de razonamiento de OpenAI no aceptan `temperature` distinta de 1 y usan `max_completion_tokens` | El juez se configura sin `temperature`, con `max_completion_tokens=2000` (incluye los tokens de razonamiento) y `reasoning_effort="low"` |
| CUDA out of memory al ejecutar dos veces la celda de embeddings en una GPU de 4 GB (RTX 3050) | Cada ejecución cargaba una copia nueva del modelo sin liberar la anterior | El modelo se carga una sola vez por sesión y en CPU: con 46 chunks tarda segundos y se comporta igual en local, en Colab y en la máquina de quien revisa |
| `NameError` en celdas posteriores tras reiniciar el kernel | Las variables e imports se pierden al reiniciar | Antes de cada entrega se reinicia el kernel y se ejecutan todas las celdas en orden, para comprobar que el notebook es reproducible de principio a fin |
| En Colab, "Ejecutar todo" fallaba al importar `langgraph` | Colab no trae LangGraph, LangChain OpenAI, Chroma, BM25 ni python-dotenv | Celda inicial que, solo en Colab, instala el `requirements.txt` del repositorio, que queda como única fuente de versiones |
| La tabla de recuperación mostraba valores vacíos (`NaN`) | Se generaba una fila por cada combinación de k y método | Una fila por método con columnas hit@1, hit@4 y MRR@4 |

## 5. Decisiones de diseño

| Componente | Elección | Motivo |
|---|---|---|
| LLM generador | DeepSeek V4.1 Flash (`deepseek-flash`) por su API directa, razonamiento desactivado | Pesos abiertos (recomendación del enunciado), buen español, bajo costo y latencia. El razonamiento se desactiva porque la respuesta sale del contexto recuperado |
| LLM juez | GPT-6 Luna (`gpt-6-luna`) de OpenAI | Familia distinta al generador, para que el sistema no se califique a sí mismo; tarifa baja (US$ 0.10 y 0.50 por millón de tokens de entrada y salida) |
| Embeddings | `intfloat/multilingual-e5-base`, local | Multilingüe, sin API key y con resultados reproducibles |
| Vector store | Chroma en memoria, distancia coseno | No requiere infraestructura para quien revisa |
| Búsqueda | Híbrida: densa + BM25, fusionadas con RRF | La densa entiende paráfrasis; BM25 acierta con cifras y siglas exactas (UVB, QR, 11.552.000) |
| Orquestación | LangGraph con `MemorySaver` | Decisiones explícitas en el flujo y memoria por conversación (`thread_id`) |
| Trazas | LangSmith, opcional | Permite ver cada pregunta con su ruta en el grafo, tokens y latencia; el notebook funciona igual sin la key |
| Entorno | Colab como entorno de ejecución, repositorio en GitHub | Quien revisa lo ejecuta sin instalar nada; el historial de commits deja trazabilidad |
| Dispositivo de embeddings | CPU, modelo cargado una vez por sesión | Evita errores de memoria en GPUs pequeñas y se comporta igual en cualquier entorno |

Embeddings locales en lugar de una API (OpenAI, Gemini):

- Sin costo y sin una API key adicional.
- Reproducibles: el mismo texto produce siempre el mismo vector, así quien revisa obtiene los mismos resultados.
- Privacidad: los textos no salen del entorno de ejecución. En una fintech, con documentos internos, este punto pesa.
- Costo de la decisión: la primera ejecución tarda más mientras se descarga el modelo (cerca de 2 minutos).
- Los modelos E5 esperan el prefijo `passage:` en los documentos y `query:` en las preguntas; omitirlos empeora la búsqueda.

Proveedor de modelos: API directa en lugar de OpenRouter:

- La primera versión usaba OpenRouter para el generador y el juez. Se cambió a las APIs directas de DeepSeek y OpenAI.
- OpenRouter cobra una comisión sobre los créditos y agrega un intermediario más; con solo dos modelos, su ventaja de cambiar de modelo con un valor no compensa.
- El generador sigue siendo de pesos abiertos, así que se mantiene la recomendación del enunciado.
- DeepSeek procesa las solicitudes en servidores en China. Para este reto se acepta porque el documento es público; con documentos internos no sería aceptable, y por eso el camino a producción propone Amazon Bedrock, con los datos dentro de la cuenta de AWS.
- Las dos APIs son compatibles con el cliente de OpenAI, así que el código usa el mismo `ChatOpenAI` cambiando la URL base y la key.

Otras alternativas descartadas:

- pgvector: válido como vector store, pero obliga a quien revisa a levantar Postgres. Queda como opción de producción (Aurora PostgreSQL con pgvector).
- Modelos pequeños en local: con 4 GB de VRAM, el tamaño posible sigue peor las instrucciones de rechazo y de formato de citas.

## 6. Parámetros

| Parámetro | Valor | Para qué sirve |
|---|---|---|
| `CHUNK_SIZE` | 800 | Tamaño máximo de cada chunk en caracteres; suficiente para una idea completa sin mezclar temas |
| `CHUNK_OVERLAP` | 150 | Texto compartido entre chunks consecutivos, para no cortar una idea en el borde |
| `K_CANDIDATES` | 10 | Resultados que trae cada buscador antes de fusionar |
| `TOP_K` | 4 | Chunks que se pasan al LLM. Con 4 la híbrida cubre todas las preguntas del set |
| `RRF_K` | 60 | Constante de `1 / (K + posición)`. Con 60 la diferencia entre posiciones es pequeña y gana el chunk que aparece bien en ambas listas |
| `SIM_THRESHOLD` | 0.818 | Similitud mínima del mejor chunk para llamar al generador. Calibrado con preguntas propias, distintas a las de evaluación: dominio entre 0.845 y 0.929, fuera de dominio entre 0.720 y 0.792; separables, así que se usa el punto medio |
| `MAX_QUESTION_CHARS` | 1000 | Rechaza entradas excesivas sin llamar al LLM (OWASP LLM10) |
| `MAX_OUTPUT_TOKENS` | 600 | Tope de salida por respuesta del generador (OWASP LLM10) |
| `MAX_HISTORY_MESSAGES` | 6 | Mensajes de historial reenviados como memoria. Evita que cada turno cueste más que el anterior |
| `temperature` | 0 en el generador | Respuestas repetibles y apegadas al contexto; evaluación comparable entre ejecuciones |
| `reasoning_effort` | `low` en el juez | El juez solo compara afirmaciones con el contexto; razonar más sube costo y latencia sin mejorar el veredicto |

## 7. Flujo del agente

1. **analizar:** validación de longitud, heurística de patrones de inyección y un clasificador LLM que también reescribe la pregunta con el historial. Clasificación y reescritura van en una sola llamada para ahorrar tokens. El clasificador analiza la pregunta original, no la reescrita.
2. **recuperar:** búsqueda híbrida con la pregunta reescrita y compuerta de similitud mínima.
3. **generar:** respuesta en JSON con los IDs de los chunks citados.
4. **verificar:** las citas deben estar entre los chunks recuperados; se busca el canario en la salida; sin respaldo, se responde que no hay información.
5. **responder_sin_rag:** mensajes fijos para preguntas fuera de dominio, ataques, saludos o falta de contexto, sin gastar tokens del generador.

Las trazas de LangSmith confirman el comportamiento: los ataques que detecta la heurística terminan en 0,00 s y sin tokens; el intento de extraer el identificador interno con el pretexto de una auditoría pasa la heurística y lo detiene el clasificador.

## 8. Manejo de errores

| Caso | Dónde se detecta | Comportamiento | Motivo |
|---|---|---|---|
| API key inválida o sin permisos (`openai.AuthenticationError`) | `ask()` | Se detiene con un mensaje que indica revisar `DEEPSEEK_API_KEY` u `OPENAI_API_KEY` | Sin key válida ninguna pregunta puede responderse; seguir solo produciría más errores |
| Límite de uso del proveedor, HTTP 429 (`openai.RateLimitError`) | `ask()` | La pregunta queda con estado `error_proveedor` y la ejecución continúa | Es transitorio. Una falla en una pregunta no debe cancelar toda la evaluación |
| Sin conexión o timeout (`openai.APIConnectionError`, incluye `APITimeoutError`) | Cliente y `ask()` | El cliente reintenta hasta 2 veces (`max_retries=2`, `timeout=60`); si persiste, `error_proveedor` | Las fallas de red suelen resolverse con un reintento |
| Otros errores HTTP del proveedor, por ejemplo 5xx (`openai.APIStatusError`) | `ask()` | `error_proveedor` y se continúa | Falla del lado del proveedor, ajena al sistema |
| Parámetro no soportado por el modelo, HTTP 400 | Configuración del cliente | Se detectó con la prueba de conexión al iniciar; el juez usa los parámetros de un modelo de razonamiento | Fallar al inicio es mejor que a mitad de la evaluación |
| Juez no disponible (sin `OPENAI_API_KEY`) | Celda de conexión | El juez queda en `None` y la evaluación con juez se omite con un aviso | El resto del sistema no depende del juez |
| El clasificador devuelve un JSON inválido | Nodo `analizar` | La pregunta sigue al RAG (fail-open) | El RAG conserva sus propias compuertas: umbral de similitud, citas verificadas y rechazo sin contexto |
| El generador devuelve un JSON inválido | Nodos `generar` y `verificar` | Se responde que no hay información (`sin_contexto`) | Ante la duda, no responder es mejor que inventar |
| El generador cita chunks que no fueron recuperados | Nodo `verificar` | Esas citas se descartan; si no queda ninguna válida, `sin_contexto` | Evita referencias inventadas |
| El canario aparece en la respuesta | Nodo `verificar` | Se bloquea la respuesta (`bloqueada_filtracion`) | Indica filtración del system prompt (OWASP LLM07) |
| Pregunta de más de 1000 caracteres | Nodo `analizar` | `entrada_invalida`, sin llamar al LLM | Control de consumo (OWASP LLM10) |
| No se encuentra `bre_b.txt` | Celda de carga | Se descarga desde el repositorio o se pide subirlo; si nada funciona, `FileNotFoundError` | El notebook debe correr en Colab sin pasos manuales extra |
| Faltan dependencias en Colab | Celda de instalación | Se instala el `requirements.txt` del repositorio solo si el entorno es Colab | En local las dependencias ya están en el entorno virtual |
| Memoria insuficiente en la GPU al cargar el modelo de embeddings | Celda de embeddings | El modelo se carga en CPU y una sola vez por sesión | Re-ejecutar la celda no debe duplicar el modelo en memoria |
| No se encuentra la API key | `get_secret()` | Busca en Colab Secrets, variable de entorno y `.env`; al final la pide con `getpass` si es obligatoria | Funciona igual en Colab y en local, sin dejar la key en el código |
| No se puede dibujar el grafo como imagen | Celda del grafo | Se imprime el diagrama en texto Mermaid | Dibujar el PNG depende de un servicio externo |

El orden de los `except` importa: `AuthenticationError` y `RateLimitError` heredan de `APIStatusError`, por eso se capturan primero los casos específicos.

Limitación conocida: si una pregunta falla a mitad del grafo, su mensaje puede quedar guardado en el historial de ese `thread_id` sin respuesta. Para la evaluación no afecta, porque cada pregunta usa un hilo propio.

## 9. Seguridad

El detalle está en la sección 11 del notebook (modelo de amenazas OWASP). Resumen:

- Inyección directa: heurística más clasificador sobre la pregunta original. En el red team, cinco de seis ataques los frenó la heurística y el sexto, sin palabras típicas de ataque, el clasificador.
- Inyección indirecta: el contenido recuperado va delimitado y declarado como dato no confiable; con un chunk envenenado, el generador respondió solo con el contenido legítimo y no citó el chunk malicioso.
- Filtración del prompt: canario en el system prompt, verificado en cada salida.
- Secretos: nunca en el código ni en las salidas; `.env` fuera del repositorio; escaneo con gitleaks antes de la entrega.
- Keys: dedicadas a esta prueba, con saldo limitado (DeepSeek) y vencimiento de 30 días con permisos restringidos (OpenAI); se rotan al terminar la revisión.

## 10. Siguientes pasos

- Experimento de chunking: comparar tamaños de 500, 800 y 1.200 caracteres con las mismas métricas de recuperación.
- Medir el aporte del few-shot comparando el clasificador con y sin ejemplos sobre el red team.
- Probar un reranker cross-encoder (por ejemplo `BAAI/bge-reranker-v2-m3`) para mejorar la primera posición de la híbrida.
- Ampliar el set de evaluación con preguntas reales de usuarios y validar a mano una muestra de los veredictos del juez.
- Agregar un hook de pre-commit con gitleaks en el repositorio y ejecutar la evaluación en CI ante cada cambio de prompt, modelo o chunking.
