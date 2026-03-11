# AI Contract Analyzer

Sistema de análisis de contratos legales en español: resume, clasifica cláusulas, detecta riesgos y genera explicaciones mediante LLM API.

**Stack:** Backend Python (FastAPI, Uvicorn), Frontend Next.js 14, React 18, TypeScript. APIs: OpenAI (LLM + text-embeddings). Indexación: FAISS (vector store local). PDF: PyMuPDF. Validación: Pydantic, Zod. Opcional: Hugging Face (transformers, PEFT/LoRA) para clasificador y modelo de riesgo locales. Deploy: Docker Compose; frontend desplegable en Vercel, backend en Railway u otro host.

## Requisitos

- Python 3.11+
- Node 20+
- Cuenta OpenAI (API key)

## Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp ../.env.example .env
# Editar .env y agregar OPENAI_API_KEY
```

Ejecutar (siempre con el venv activado):

```bash
source .venv/bin/activate
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

En macOS, si el proceso crashea con un error de OpenMP (libomp), el backend ya setea `KMP_DUPLICATE_LIB_OK=TRUE` al arrancar. Si usás otro punto de entrada, podés exportar esa variable antes de correr uvicorn.

### Linting y formato (Python)

El backend usa [Ruff](https://docs.astral.sh/ruff/) para lint y formateo. Instalación de dependencias de desarrollo:

```bash
cd backend
pip install -r requirements-dev.txt
```

Comandos útiles:

```bash
ruff check api ai ingestion rag config.py training   # solo lint
ruff check api ai ingestion rag config.py training --fix   # lint y auto-fix
ruff format api ai ingestion rag config.py training  # formatear
```

O desde `backend/`: `make lint` y `make format`.

## Frontend

```bash
cd frontend/nextjs-app
npm install
npm run dev
```

Configurar `NEXT_PUBLIC_API_URL=http://localhost:8000` si el backend corre en otro host.

## Docker

Con Docker Compose se levantan **Postgres (pgvector)** + backend + frontend. Todo el estado (análisis y RAG) queda en la base de datos.

```bash
cp .env.example .env
# Editar .env y agregar OPENAI_API_KEY real
docker compose up --build
```

- **Postgres**: imagen `pgvector/pgvector:pg16`; usuario/DB por defecto `app`/`app` (vars `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`).
- Backend: http://localhost:8000 (usa `DATABASE_URL` inyectada por Compose).
- Frontend: http://localhost:3000
- API docs: http://localhost:8000/docs

## Uso

1. Abrir http://localhost:3000
2. Subir un PDF de contrato
3. Ver el score de riesgo, resumen y detalle por cláusula con explicaciones y recomendaciones

## Analizar con base en un dataset de contratos (RAG)

Para que el análisis use un **dataset grande de contratos** como referencia (el LLM recibe fragmentos similares y explica en ese contexto), indexá un dataset de Hugging Face en el vector store. Datasets recomendados:

| Preset | Descripción |
|--------|-------------|
| `spalaw` | **LenguajeNaturalAI/SpaLawEx** — Preguntas de exámenes legales españoles. |
| `spanish_legal` | **Ramitha/spanish-legal-data** — Datos legales en español (gran volumen). |
| `legal_contracts` | **hugsid/legal-contracts** — Contratos legales (~38k, inglés). |

Estos datasets están en formato Parquet en el Hub (sin scripts de carga). Desde `backend/` con el venv activado y `OPENAI_API_KEY` en `.env`:

```bash
source .venv/bin/activate
python -m rag.seed_from_dataset --list-presets
python -m rag.seed_from_dataset --dataset spalaw --max-samples 5000
python -m rag.seed_from_dataset --dataset spanish_legal --max-samples 3000
```

Para reemplazar el índice en vez de sumar: `--no-merge`.

Ver presets disponibles:

```bash
python -m rag.seed_from_dataset --list-presets
```

Por defecto se **fusiona** con el índice existente (si ya tenés archivos en `datasets/legal_knowledge/` indexados). Para reemplazar todo: `--no-merge`. Tras indexar, los próximos análisis usarán esos fragmentos como contexto en el prompt.

## Entrenar modelos con Hugging Face

El MVP incluye scripts para fine-tuning con **transformers**, **datasets**, **peft** y **evaluate** (todo el ecosistema Hugging Face). Podés entrenar un clasificador de cláusulas y un modelo de riesgo sobre RoBERTa-base-bne (español) con LoRA.

Requisitos: GPU recomendada (o Google Colab). Desde el directorio `backend`:

**1. Preparar datos**

- Opción A: archivo JSONL con líneas `{"text": "...", "clause_type": "termination|liability|...", "risk_level": "low|medium|high"}`. Ver `datasets/annotations.jsonl.example`.
- Opción B: dataset de Hugging Face (ej. `cuadros/contract_clauses`).

```bash
cd backend
PYTHONPATH=. python training/prepare_dataset.py --source jsonl --path datasets/annotations.jsonl
```

**2. Entrenar clasificador de cláusulas (LoRA)**

```bash
PYTHONPATH=. python training/train_classifier.py --epochs 5 --batch-size 4 --grad-accum 4
```

**3. Entrenar modelo de riesgo (LoRA)**

```bash
PYTHONPATH=. python training/train_risk_model.py --epochs 5 --batch-size 4 --grad-accum 4
```

Los adaptadores se guardan en `data/adapters/clause_classifier` y `data/adapters/risk_model`. Para usarlos en la API, en `.env`:

- `USE_LOCAL_CLASSIFIER=true`
- `USE_LOCAL_RISK_MODEL=true`

Así la API usará los modelos entrenados para clasificación y riesgo; el LLM de OpenAI sigue usándose para el resumen y las explicaciones.

## Estructura

- `backend/`: FastAPI, parser PDF, segmentación de cláusulas, LLM (OpenAI), RAG (FAISS), risk score
- `backend/training/`: scripts con Hugging Face (prepare_dataset, train_classifier, train_risk_model)
- `frontend/nextjs-app/`: Next.js, upload, gauge de riesgo, lista de cláusulas, panel de detalle
- `docs/`: Planes del proyecto (Contract Analyzer y AI Analytics SaaS)
# ai-contracts-analyzer
