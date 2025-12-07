# microservice-api – Wiki del Backend

Esta wiki documenta el backend de la solución **DevOps Text Toolkit**, implementado como un **microservicio FastAPI** desplegado en **AWS Lambda** detrás de **API Gateway HTTP**.

Su objetivo es explicar en detalle:

- Qué responsabilidad tiene este servicio.
- Cómo se estructura el código.
- Cómo se prueba y se despliega (CI/CD).
- Cómo se integra con el resto de la plataforma (infra y frontend).
- Decisiones técnicas clave y cómo mantenerlo en el tiempo.

---

## 🎯 Rol del backend en la plataforma

`microservice-api` es el **servicio de negocio** de la solución.
Su responsabilidad principal es exponer una API HTTP que permita:

- Validar el estado del sistema (`/health`, `/info`).
- Analizar texto (`/analyze`).
- Analizar contraseñas (`/analyze/password`).

Este backend **no renderiza vistas** ni sirve estáticos: es un microservicio de API pura que el frontend (React en S3) consume vía API Gateway.

---

## 🧩 Contexto en la arquitectura

A alto nivel, el backend se ubica así dentro de la arquitectura:

```mermaid
graph LR
    %% Estilos
    classDef aws fill:#FF9900,stroke:#232F3E,color:white;
    classDef react fill:#61DAFB,stroke:#20232A,color:black;
    classDef code fill:#3776AB,stroke:#white,color:white;

    subgraph Client ["🖥️ Cliente / Frontend"]
        direction TB
        FE[React App en S3]:::react
    end

    subgraph AWS ["☁️ Infraestructura (Terraform)"]
        GW[API Gateway HTTP]:::aws
        Lambda[AWS Lambda Runtime]:::aws
    end

    subgraph App ["🐍 Microservice-API (Este Repo)"]
        direction TB
        Mangum[Mangum Adapter]:::code
        FastAPI[FastAPI App]:::code
        Logic[Lógica de Negocio<br/>Análisis Texto/Pass]:::code
    end

    %% Conexiones
    FE -->|fetch VITE_API_URL| GW
    GW -->|Proxy / Enruta| Lambda
    Lambda -->|Invoca Handler| Mangum
    Mangum -->|Traduce a ASGI| FastAPI
    FastAPI -->|Procesa| Logic

```

- **Frontend** → llama a la API usando `VITE_API_URL`.
- **API Gateway** → expone los endpoints públicamente y enruta las peticiones.
- **Lambda** → ejecuta FastAPI usando Mangum como adaptador ASGI → Lambda.
- **Terraform** ([infra-terraform](https://github.com/enrique-parada/infra-terraform/tree/main)) → crea Lambda, API Gateway y wiring necesario.
- **Este repo** → contiene exclusivamente el **código de la API** y su configuración de CI.

## 🧱 Tecnologías clave

El backend usa:

- **Python 3.12**
- **FastAPI** – Framework web asíncrono.
- **Pydantic** – Validación y tipado de datos (requests/responses).
- **Mangum** – Adaptador ASGI para correr FastAPI en Lambda.
- **pytest** – Testing.
- **GitHub Actions** – CI (tests + lint + seguridad).
- **Terraform** ([infra-terraform](https://github.com/enrique-parada/infra-terraform/tree/main)) – Infra que hospeda esta API.

---

## 🏗️ Resumen de endpoints

El servicio expone:

- `GET /health`  
  Comprobación rápida de salud del servicio (usado por monitoreo o readiness checks).

- `GET /info`  
  Metadatos del servicio (nombre, versión, entorno). Útil para debugging y trazabilidad.

- `POST /analyze`  
  Entrada:
  ```json
  { "text": "Hola DevOps 123" }
  ```
  Salida: longitud, cantidad de palabras y algunas características (números, mayúsculas, etc.).

- `POST /analyze/password`  
  Entrada:
  ```json
  { "password": "MyP@ssw0rd!" }
  ```
  Salida: score simple + flags de complejidad (tamaño, números, mayúsculas, símbolos).

La lógica de negocio es intencionalmente sencilla: el foco de la prueba está en **cómo se construye, despliega y asegura** el servicio, más que en la complejidad del dominio.

---

## 🗂️ Estructura básica del repositorio

A grandes rasgos:

```text
microservice-api/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI app + rutas + handler Mangum
│   ├── config.py        # Configuración (APP_ENV, etc.)
│   └── models.py        # Modelos Pydantic (requests/responses)
├── main.py              # Bridge para Lambda (reexporta handler)
├── tests/
│   └── test_main.py     # Tests de los endpoints
├── scripts/
│   └── build_lambda_zip.sh  # Script de empaquetado para Lambda
├── requirements.txt
├── requirements-dev.txt     # Herramientas de desarrollo (ruff, bandit)
└── .github/workflows/ci.yml # CI: tests + lint + seguridad
```

Más detalles se desarrollan en las páginas específicas de esta wiki.

---

## 🔁 Flujo de desarrollo y despliegue (vista rápida)

1. **Desarrollo local**
   - Se trabaja sobre ramas `feature/*`.
   - Se ejecuta la API localmente con `uvicorn app.main:app --reload`.
   - Se ejecutan tests con `pytest`.

2. **CI – GitHub Actions**
   - En cada push/PR a `develop`/`main`:
     - Se corren tests (`pytest`).
     - Se ejecuta lint (`ruff`).
     - Se ejecuta análisis de seguridad (`bandit`).
   - Los checks son requeridos antes de mergear.

3. **Empaquetado Lambda**
   - Se usa `scripts/build_lambda_zip.sh` para generar `backend.zip`.
   - El ZIP se copia al repo de infra (`infra-terraform`) para ser usado por Terraform.

4. **Despliegue**
   - Terraform actualiza la Lambda que usa este ZIP.
   - API Gateway queda expuesta en una URL del tipo:
     - `https://<id>.execute-api.<region>.amazonaws.com`

---

## 📚 Estructura de la wiki del backend

Esta wiki se organiza en las siguientes páginas:

1. **Inicio (esta página)**  
   Visión general del backend, rol en la arquitectura y contexto.

2. **Arquitectura interna del backend**  
   - Detalle de FastAPI, Mangum y estructura de módulos.
   - Manejo de configuración y modelos Pydantic.

3. **CI/CD del backend**  
   - Pipeline de GitHub Actions.
   - Tests, linting, bandit.
   - Reglas de protección de ramas específicas de este repo.

4. **Contratos de la API (endpoints y modelos)**  
   - Descripción detallada de cada endpoint.
   - Esquemas de entrada/salida (Pydantic models).

5. **Empaquetado y despliegue en Lambda**  
   - Explicación del script `build_lambda_zip.sh`.
   - Rol de `main.py` como bridge para el handler de Lambda.
   - Relación con el repo `infra-terraform`.

6. **Operación y troubleshooting**  
   - Cómo depurar errores desde CloudWatch Logs.
   - Errores típicos (handler, dependencias, CORS) y su solución.
