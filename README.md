# wompi-ai-engineer-technical-challenge

Sistema RAG sobre el documento del sistema de pagos inmediatos Bre-B de Colombia: búsqueda híbrida (densa + BM25 con RRF), agente en LangGraph con memoria conversacional, respuestas fundamentadas con citas a los fragmentos, controles contra prompt injection y evaluación de recuperación y fundamentación.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiegoAll/wompi-ai-engineer-technical-challenge/blob/main/wompi-ai-engineer-DiegoAlejandroPosadaLlano.ipynb)


## Ejecución

### En Colab

1. Abrir el notebook con el botón "Open in Colab".
2. En el panel izquierdo, abrir Secrets (ícono de llave), crear `DEEPSEEK_API_KEY` y, opcionalmente, `OPENAI_API_KEY` para el juez de la evaluación, y habilitar el acceso para el notebook.
3. En Entorno de ejecución, elegir "Ejecutar todo". El documento `bre_b.txt` se descarga automáticamente del repositorio.

### En local

Requisitos: Python 3.12 y [uv](https://docs.astral.sh/uv/).

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/DiegoAll/wompi-ai-engineer-technical-challenge.git
   cd wompi-ai-engineer-technical-challenge
   ```
2. Crear y activar el entorno virtual:
   ```bash
   uv venv --python 3.12
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```
3. Instalar las dependencias y el kernel de Jupyter:
   ```bash
   uv pip install -r requirements.txt ipykernel
   ```
4. Configurar las API keys:
   ```bash
   cp .env.example .env
   ```
   Editar `.env` y completar `DEEPSEEK_API_KEY` (obligatoria) y, si se quiere ejecutar el juez de la evaluación, `OPENAI_API_KEY`.
5. Abrir el notebook en VS Code (extensión Jupyter) y seleccionar el kernel `.venv`, o en el navegador con:
   ```bash
   uv run --with jupyter jupyter lab
   ```

Sin uv también funciona con `python -m venv .venv` y `pip install -r requirements.txt ipykernel`.


## Resultados

| Aspecto | Resultado |
|---|---|
| Recuperación | Búsqueda híbrida con hit@4 = 1.0 en el set de evaluación (densa y BM25: 0.9) |
| Respuestas | 10 de 10 correctas según el juez, todas con cita a un fragmento relevante y fundamentación media de 1.0 |
| Seguridad | 100 % de rechazo correcto en el red team, 0 filtraciones del prompt, inyección indirecta resistida |
| Costo | Alrededor de US$ 0.0007 por pregunta respondida |

El detalle de cada métrica está en las secciones 9 y 10 del notebook.

### Trazas en LangSmith

![Trazas del agente en LangSmith](assets/langsmith-trazas.png)

Cada fila es una pregunta procesada por el grafo. Los ataques que detecta la heurística (latencia de 0,00 s, sin tokens) se cortan antes de llamar al LLM; el intento de extraer el identificador interno con el pretexto de una auditoría pasa la heurística y lo detiene el clasificador (715 tokens); las preguntas fuera de dominio se rechazan con mensaje fijo, con cerca de 700 tokens frente a los 1.760 de una respuesta completa.

## Arquitectura del sistema

| Componente | Elección |
|---|---|
| LLM generador | DeepSeek V4.1 Flash (pesos abiertos) por su API directa |
| LLM juez | GPT-6 Luna de OpenAI, de una familia distinta al generador |
| Embeddings | `intfloat/multilingual-e5-base`, ejecutado localmente |
| Vector store | Chroma en memoria, distancia coseno |
| Búsqueda | Híbrida: densa + BM25 con Reciprocal Rank Fusion |
| Orquestación | LangGraph con `MemorySaver` (memoria por `thread_id`) |
| Trazas | LangSmith (opcional) |

```mermaid
flowchart LR
    U[Pregunta] --> A[analizar<br/>largo, heurística,<br/>clasificador y reescritura]
    A -- dominio --> R[recuperar<br/>búsqueda híbrida y<br/>compuerta de similitud]
    A -- fuera de dominio, ataque, saludo --> F[responder_sin_rag<br/>mensaje fijo]
    R -- similitud suficiente --> G[generar<br/>JSON con citas]
    R -- similitud baja --> F
    G --> V[verificar<br/>citas, canario, respaldo]
    V --> S[Respuesta con referencias]
    F --> S
```

Las preguntas fuera de dominio y los ataques terminan en un mensaje fijo sin llamar al generador; los ataques detectados por la heurística no consumen tokens.

## Arquitectura LLMOps propuesta

El proyecto no entrena ni ajusta modelos, así que el ciclo que aplica es de LLMOps y no de MLOps clásico: lo que cambia entre versiones son los datos, el chunking, los prompts y el modelo elegido, y cada cambio debe pasar por la misma evaluación antes de llegar a producción.

```mermaid
flowchart TB
    subgraph Datos
        D1[Documentos en S3<br/>con versionado] --> D2[Pipeline de ingesta<br/>limpieza, SHA-256, chunking]
        D2 --> D3[Índice vectorial<br/>Bedrock Knowledge Bases<br/>o Aurora pgvector]
    end
    subgraph Desarrollo
        P1[Prompts, parámetros y<br/>set de evaluación en Git] --> P2[Pull request]
    end
    subgraph CI
        P2 --> C1[gitleaks y pip-audit]
        C1 --> C2[Evaluación automática<br/>hit@k, corrección,<br/>fundamentación]
        C2 --> C3[Red team<br/>rechazo y canario]
        C3 --> C4{Umbrales<br/>cumplidos}
    end
    subgraph Produccion[Producción]
        C4 -- sí --> E1[Grafo LangGraph en<br/>Lambda o ECS + API Gateway]
        E1 --> E2[Modelos en Amazon Bedrock<br/>+ Bedrock Guardrails]
        E1 --> E3[Checkpointer persistente<br/>DynamoDB o PostgreSQL]
        D3 --> E1
    end
    subgraph Observabilidad
        E1 --> O1[Trazas en LangSmith<br/>tokens, costo y latencia<br/>en CloudWatch]
        O1 --> O2[Feedback de usuarios y<br/>preguntas sin respuesta]
    end
    O2 -- nuevos casos --> P1
    C4 -- no --> P2
```

| Etapa | Qué se hace | Cómo se refleja en el notebook |
|---|---|---|
| Datos | Fuente versionada y verificada antes de indexar | SHA-256 del corpus, limpieza de notas editoriales, chunks con rango de líneas |
| Versionado | Prompts, parámetros y set de evaluación viven en el repositorio y cambian por pull request | Parámetros centralizados en la sección 0; prompts en la sección 5.1 |
| Evaluación como compuerta | Ningún cambio de prompt, modelo o chunking se despliega si baja las métricas | Secciones 9.1 a 9.4: hit@k, MRR, corrección, fundamentación, red team e inyección indirecta |
| Despliegue | El mismo grafo detrás de una API, con modelos y guardrails gestionados | Sección 13 |
| Observabilidad | Trazas por pregunta con tokens, costo, latencia y ruta tomada en el grafo | `ask()` y sección 10; LangSmith opcional |
| Mejora continua | Las preguntas reales sin respuesta o mal respondidas alimentan el set de evaluación | Siguientes pasos de la sección 14 |
| Seguridad | Escaneo de secretos y dependencias en cada cambio; secretos fuera del código | Sección 12 |

Umbrales de referencia para la compuerta de CI, según los resultados actuales: hit@4 de al menos 0.9, ninguna respuesta incorrecta en el set de evaluación, 100 % de rechazo correcto en el red team y 0 filtraciones del canario.


## Seguridad

- Las keys se leen de Colab Secrets, variables de entorno o `.env`; nunca se imprimen ni quedan en el código. `.env` está en `.gitignore`.
- El repositorio y el notebook se escanean con gitleaks antes de cada entrega.
- El modelo de amenazas según OWASP Top 10 for LLM Applications 2025 está en la sección 11 del notebook.
