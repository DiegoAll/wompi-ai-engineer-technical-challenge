# wompi-ai-engineer-technical-challenge


Sistema RAG sobre el documento del sistema de pagos inmediatos Bre-B de Colombia: búsqueda híbrida (densa + BM25 con RRF), agente en LangGraph con memoria conversacional, respuestas fundamentadas con citas a los fragmentos, controles contra prompt injection y evaluación de recuperación y fundamentación.



[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DiegoAll/wompi-ai-engineer-technical-challenge/blob/main/wompi-ai-engineer-DiegoAlejandroPosadaLlano.ipynb)


## Ejecución local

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
4. Configurar la API key:
   ```bash
   cp .env.example .env
   ```
   Editar `.env` y completar `OPENROUTER_API_KEY`.
5. Abrir el notebook en VS Code (extensión Jupyter) y seleccionar el kernel `.venv`, o en el navegador con:
   ```bash
   uv run --with jupyter jupyter lab
   ```

Sin uv también funciona con `python -m venv .venv` y `pip install -r requirements.txt ipykernel`.