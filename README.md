# Normativa Agéntica 🎓🤖

**Multi-agent RAG assistant that answers questions about Universidad de Antioquia regulations, with source citations and a validation step before every answer.**

![3rd place](https://img.shields.io/badge/🥉_3rd_place-Hackathon_Desafío_Agéntico_2026-CD7F32?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Status](https://img.shields.io/badge/status-in_development-yellow?style=flat-square)

## Overview

University regulations are long, scattered across PDFs and hard to search. Normativa Agéntica lets students and professors ask questions in natural language and get answers grounded in the official documents.

The project started at the **Hackathon Desafío Agéntico 2026** (UdeA Systems Engineering Department), where our team **JJJFAR won 3rd place**, and I keep developing it as a personal project.

## How it works

1. **Orchestrator** (LangGraph state graph) classifies each question with keyword routing plus an LLM fallback and sends it to the right specialist.
2. **Specialized RAG sub-agents** search their own vector store: one for the general student regulations (undergraduate and graduate) and one for the professors' statute.
3. **Validator agent** checks grounding, citations and relevance. If the answer is not well supported, the user gets a low-confidence notice instead of a made-up answer.
4. A **background ingestion service** loads and chunks documents from the university's regulations portal.

Design patterns: orchestrator–subagents, supervisor and agents-as-tools. Prompts live in versioned YAML files under `app/prompts/`.

## Tech stack

| Layer | Tools |
|---|---|
| Agents & orchestration | LangGraph, LangChain |
| Configuration & validation | Pydantic, pydantic-settings, python-dotenv |
| API | FastAPI, Uvicorn |
| Persistence | SQLAlchemy (SQLite in development, PostgreSQL in production) |
| Frontend | React + Vite |
| Quality | pytest, ruff, mypy |

## Project structure

```
app/
├── agents/      # orchestrator, RAG sub-agents, validator
├── api/         # FastAPI app and routes
├── core/        # LLM, embeddings, chunking, ingestion, vector stores, schemas
└── prompts/     # versioned YAML prompts
frontend/        # React SPA
tests/           # pytest suite
docs/            # design notes and source regulations
```

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
# add your LLM provider credentials to a .env file (see app/core/llm.py)
uvicorn app.api.main:app --reload
pytest
```

Frontend: `cd frontend && npm install && npm run dev`

---

## Documentación técnica (español)

Proyecto para construir agentes orientados a normativa, con orquestacion por grafo de estados y rutas especializadas para documentos internos y consulta web en vivo.

## Arquitectura objetivo

El sistema separa responsabilidades por tipo de consulta y valida la calidad de la respuesta antes de entregarla al usuario.

```mermaid
flowchart TD
    UI[Frontend: React SPA]
    ORQ[Orquestador<br/>LangGraph - grafo de estados]
    
    subgraph Sub-agentes RAG
        AG_REGL[Agente de Reglamento<br/>RAG sobre reglamento general]
        AG_PROF[Agente de Profesores<br/>RAG sobre estatuto docente]
    end

    VS_REGL[(Vector Store<br/>Embeddings Reglamento)]
    VS_PROF[(Vector Store<br/>Embeddings Estatuto)]
    
    WEB_UDEA[Portal Normativo UdeA<br/>normativa.udea.edu.co]
    BG_SVC[Servicio Background<br/>Ingesta asíncrona]
    
    VAL{Validador<br/>Fundamentación + cita + relevancia}
    RESP[Respuesta final<br/>o aviso de baja confianza]

    UI <==>|API / WebSockets| ORQ
    ORQ -->|ruta reglamento| AG_REGL
    ORQ -->|ruta estatuto profes| AG_PROF
    
    AG_REGL --> VS_REGL
    AG_PROF --> VS_PROF
    
    WEB_UDEA -->|Peticiones HTTP / Extracción| BG_SVC
    BG_SVC -->|Alimentación continua| VS_PROF
    
    VS_REGL --> VAL
    VS_PROF --> VAL
    
    VAL -->|rechaza, feedback| ORQ
    VAL -->|aprueba| RESP
    RESP --> UI

    linkStyle 9 stroke-dasharray: 4 3
```

## Patrones arquitectonicos

- Patron orquestador y subagentes.
- Patron supervisor.
- Agentes como tools.

## Componentes Implementados

### Orquestador
Componente central que enruta consultas hacia el agente especializado correcto.
- ✅ Routing por keywords + LLM fallback
- ✅ Mocks para testing
- ✅ Entry points inyectables para componentes reales

**Documentación completa:** [docs/orchestrator-implementation.md](docs/orchestrator-implementation.md)

## Stack recomendado para desarrollo y produccion

### Objetivo del entorno

- Crear agentes modulares y extensibles.
- Probar flujos localmente con trazas claras.
- Gestionar configuracion por entorno sin secretos en codigo.
- Escalar a API/servicio productivo sin rehacer la base.

### Dependencias base

#### Orquestacion y agentes

- langchain
- langgraph
- langchain-openai (u otro proveedor)
- langchain-community

#### Configuracion y validacion

- python-dotenv
- pydantic
- pydantic-settings

#### Desarrollo y calidad

- rich
- pytest
- pytest-asyncio
- ruff
- mypy

### Produccion

#### API y ejecucion

- fastapi
- uvicorn
- gunicorn (opcional segun despliegue)

#### Observabilidad

- langsmith
- logging estandar o structlog
- opentelemetry-api y opentelemetry-sdk

#### Persistencia y estado

- sqlalchemy
- alembic
- sqlite en desarrollo
- postgresql en produccion

#### Memoria y busqueda vectorial

- chromadb para prototipos
- faiss-cpu para uso local de alto rendimiento
- pgvector cuando se trabaja con PostgreSQL

### Utilidades opcionales

- httpx
- tenacity
- cachetools
- orjson
- typer
- docker

## Estructura sugerida

```txt
app/
	agents/
	tools/
	prompts/
	memory/
	api/
	core/
tests/
docs/
.env.example
main.py
pyproject.toml
README.md
```

## Mejores practicas

- Mantener configuracion en variables de entorno.
- Separar agentes, tools y prompts por modulos.
- Validar entradas y salidas con pydantic.
- Implementar pruebas unitarias por tool y por flujo.
- Instrumentar trazas desde el inicio.
- Empezar con pocas dependencias y crecer por necesidad.
- Documentar secretos requeridos en .env.example.
- Fijar versiones cuando el sistema entre en fase estable.

## Arranque minimo recomendado

Base inicial para comenzar rapido:

- langchain
- langgraph
- python-dotenv
- pydantic
- pytest
- ruff
- rich
Documento de detalle adicional: [docs/stack-recomendado.md](docs/stack-recomendado.md)
