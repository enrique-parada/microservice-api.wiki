# Arquitectura interna del backend

Esta página describe en detalle cómo está organizado el código del backend `microservice-api`, cómo se estructura la aplicación FastAPI, cómo se integra con Mangum para AWS Lambda y cómo se gestionan la configuración y los modelos de datos.

---

## 🧱 Componentes principales

A nivel de código, el backend se organiza en tres bloques principales:

- **Aplicación FastAPI** (`app/main.py`)
- **Modelos y validación** (`app/models.py`)
- **Configuración** (`app/config.py`)
- **Bridge para Lambda** (`main.py` en la raíz)

Estructura resumida:

```text
microservice-api/
├── app/
│   ├── __init__.py
│   ├── main.py      # Definición de FastAPI, rutas y handler
│   ├── config.py    # Configuración y constantes
│   └── models.py    # Modelos Pydantic (requests/responses)
└── main.py          # Reexporta handler para Lambda
```

---

## 🧬 Aplicación FastAPI (`app/main.py`)

Aquí se define la instancia principal de FastAPI, los endpoints y el handler para Lambda a través de Mangum.

Estructura típica simplificada:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from mangum import Mangum

from . import config
from .models import (
    AnalyzeTextRequest,
    AnalyzeTextResponse,
    AnalyzePasswordRequest,
    AnalyzePasswordResponse,
    InfoResponse,
)

app = FastAPI(
    title="DevOps Text Toolkit API",
    version="1.0.0",
)

# CORS middleware para permitir llamadas desde el frontend (S3 / Vite)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # en producción se restringiría
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/info", response_model=InfoResponse)
def info():
    return InfoResponse(
        service=config.SERVICE_NAME,
        version=config.APP_VERSION,
        environment=config.APP_ENV,
    )

@app.post("/analyze", response_model=AnalyzeTextResponse)
def analyze_text(payload: AnalyzeTextRequest):
    # Lógica de análisis de texto
    ...

@app.post("/analyze/password", response_model=AnalyzePasswordResponse)
def analyze_password(payload: AnalyzePasswordRequest):
    # Lógica de análisis de contraseña
    ...

# Handler para AWS Lambda
handler = Mangum(app)
```

Puntos clave:

- **`FastAPI`** proporciona la definición de rutas y la documentación automática.
- **`CORSMiddleware`** permite que el frontend (otro origen) consuma la API sin errores de CORS.
- **`handler = Mangum(app)`** es el punto de entrada compatible con AWS Lambda.

---

## ⚙️ Configuración (`app/config.py`)

Este módulo centraliza la configuración básica del servicio, típicamente leyendo variables de entorno y exponiéndolas como constantes.

Ejemplo simplificado:

```python
import os

SERVICE_NAME = "devops-text-toolkit-api"
APP_VERSION = "1.0.0"
APP_ENV = os.getenv("APP_ENV", "dev")
```

El objetivo es:

- Evitar valores mágicos dispersos en el código.
- Facilitar el cambio de entorno (`dev`, `stage`, `prod`) sin modificar lógica.
- Permitir override mediante variables de entorno en Lambda o en local.

---

## 📦 Modelos y contratos de datos (`app/models.py`)

Los modelos definen la forma de los datos de entrada y salida de la API usando **Pydantic**. Esto permite:

- Validar automáticamente la estructura y tipos de los requests.
- Documentar claramente el contrato de cada endpoint (Swagger / OpenAPI).
- Generar respuestas tipadas.

Ejemplo simplificado:

```python
from pydantic import BaseModel

class AnalyzeTextRequest(BaseModel):
    text: str

class AnalyzeTextResponse(BaseModel):
    text: str
    length: int
    word_count: int
    has_numbers: bool
    has_uppercase: bool

class AnalyzePasswordRequest(BaseModel):
    password: str

class AnalyzePasswordResponse(BaseModel):
    score: int
    length: int
    has_numbers: bool
    has_uppercase: bool
    has_special_chars: bool

class InfoResponse(BaseModel):
    service: str
    version: str
    environment: str
```

Ventajas:

- Si el frontend envía un payload inválido, FastAPI/Pydantic responde con un error 422 estructurado.
- Los modelos se reutilizan como `response_model` en las rutas, garantizando salidas consistentes.

---

## 🔗 Bridge para AWS Lambda (`main.py` en la raíz)

Además de `app/main.py`, existe un `main.py` en la raíz del repositorio, cuyo único propósito es actuar como puente para el handler de Lambda.

Contenido típico:

```python
from app.main import handler  # noqa: F401
```

Por qué existe:

- AWS Lambda permite configurar el handler como `<módulo>.<función>`, por ejemplo:
  - `app.main.handler`
  - `main.handler`
- Al reexportar `handler` desde el módulo raíz `main`, es posible configurar la Lambda de forma flexible:
  - Usar `main.handler` sin exponer la estructura interna de `app/`.
- Ruff marca este import como “no usado”, por eso se añade `# noqa: F401` para indicarle que es intencional.

---

## 🧪 Lógica de negocio y decisiones

La lógica de negocio es deliberadamente simple para esta prueba técnica:

- El objetivo no es crear un motor de análisis sofisticado, sino demostrar:
  - Estructura limpia de un microservicio.
  - Validación de datos.
  - Buenas prácticas de empaquetado para Lambda.
  - Fácil testeo de endpoints.

Algunas decisiones:

- **Endpoints pequeños y claros** → facilitan testing y documentación.
- **Separación de modelos** → el contrato de la API es explícito y versionable.
- **CORS habilitado de forma global** → simplifica la integración con el frontend en S3.
- **Stateless** → no se guarda estado en memoria de Lambda; la función es idempotente.

---

## 🧪 Ejecución local vs Lambda

### Ejecución local

Para desarrollo:

- Se usa `uvicorn app.main:app --reload`.
- No se involucra Mangum explícitamente (aunque está presente).
- Se aprovechan las herramientas de debug y hot reload.

### Ejecución en Lambda

Para producción/dev en AWS:

- Terraform despliega una Lambda con este código.
- El handler configurado es `app.main.handler` o `main.handler`.
- API Gateway actúa como front door, convirtiendo HTTP ↔︎ eventos Lambda.

El código está escrito para ser **agnóstico del entorno**:
- No hay diferencias de lógica entre local y Lambda.
- Solo cambia el “wrapper” (Uvicorn vs Lambda+APIGW).

---

## ✅ Resumen

- La arquitectura interna del backend se basa en una separación clara:
  - **FastAPI** para las rutas y HTTP.
  - **Pydantic** para contratos de datos.
  - **Mangum** como adaptador para Lambda.
  - **config.py** para la configuración del entorno.
- El diseño favorece:
  - Facilidad de testeo.
  - Despliegue serverless.
  - Evolución posterior (añadir más endpoints o lógica sin romper la base).
