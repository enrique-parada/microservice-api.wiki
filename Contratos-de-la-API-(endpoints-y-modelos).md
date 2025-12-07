Esta página describe en detalle los **endpoints** del backend `microservice-api` y los **modelos de datos** (requests y responses) que definen el contrato de la API.

---

## 📚 Visión general

La API expone cuatro endpoints principales:

1. `GET /health`
2. `GET /info`
3. `POST /analyze`
4. `POST /analyze/password`

Los modelos se encuentran en `app/models.py` y están implementados con **Pydantic**.  
Esto garantiza:

- Validación automática de tipos y estructura.
- Documentación automática en el esquema OpenAPI.
- Errores consistentes cuando el cliente envía datos inválidos.

---

## 1️⃣ GET /health

**Ruta:** `/health`  
**Método:** `GET`  
**Autenticación:** No requerida.

### Propósito

Comprobar que el servicio está en funcionamiento.  
Puede ser usado por sistemas de monitoreo o checks de readiness/liveness.

### Request

Sin body ni parámetros.

### Response

```json
{
  "status": "ok"
}
```

Este endpoint no usa un modelo Pydantic específico para la respuesta, pero podría definirse uno si se quisiera tipar más fuerte.

---

## 2️⃣ GET /info

**Ruta:** `/info`  
**Método:** `GET`  
**Autenticación:** No requerida.

### Propósito

Entregar metadatos del servicio, útiles para:

- Debugging.
- Ver qué versión está desplegada.
- Ver en qué entorno se está ejecutando (`dev`, `stage`, `prod`, etc.).

### Request

Sin body ni parámetros.

### Response model

En `app/models.py`:

```python
class InfoResponse(BaseModel):
    service: str
    version: str
    environment: str
```

### Ejemplo de respuesta

```json
{
  "service": "devops-text-toolkit-api",
  "version": "1.0.0",
  "environment": "dev"
}
```

---

## 3️⃣ POST /analyze

**Ruta:** `/analyze`  
**Método:** `POST`  
**Content-Type:** `application/json`

### Propósito

Analizar un texto y devolver métricas básicas que pueden ser usadas por el frontend para mostrar información al usuario.

### Request model

En `app/models.py`:

```python
class AnalyzeTextRequest(BaseModel):
    text: str
```

Ejemplo de request:

```json
{
  "text": "Hola DevOps 123"
}
```

### Response model

```python
class AnalyzeTextResponse(BaseModel):
    text: str
    length: int
    word_count: int
    has_numbers: bool
    has_uppercase: bool
```

Significado de campos:

- `text` – Texto original recibido.
- `length` – Longitud del texto (número de caracteres).
- `word_count` – Número de palabras según una separación simple por espacios.
- `has_numbers` – `true` si el texto contiene dígitos.
- `has_uppercase` – `true` si el texto contiene letras mayúsculas.

Ejemplo de respuesta:

```json
{
  "text": "Hola DevOps 123",
  "length": 14,
  "word_count": 3,
  "has_numbers": true,
  "has_uppercase": true
}
```

---

## 4️⃣ POST /analyze/password

**Ruta:** `/analyze/password`  
**Método:** `POST`  
**Content-Type:** `application/json`

### Propósito

Realizar un análisis simple de la fortaleza de una contraseña.  
No pretende ser un medidor industrial, sino un ejemplo para mostrar:

- Validación de entrada.
- Lógica de negocio sencilla.
- Uso de flags booleanos y score numérico.

### Request model

En `app/models.py`:

```python
class AnalyzePasswordRequest(BaseModel):
    password: str
```

Ejemplo de request:

```json
{
  "password": "MyP@ssw0rd!"
}
```

### Response model

```python
class AnalyzePasswordResponse(BaseModel):
    score: int
    length: int
    has_numbers: bool
    has_uppercase: bool
    has_special_chars: bool
```

Posible lógica (ilustrativa):

- `length >= 8` → suma puntos.
- Contiene números (`0-9`) → suma puntos.
- Contiene mayúsculas → suma puntos.
- Contiene caracteres especiales (`!@#$%^&*`, etc.) → suma puntos.

Ejemplo de respuesta:

```json
{
  "score": 4,
  "length": 10,
  "has_numbers": true,
  "has_uppercase": true,
  "has_special_chars": true
}
```

---

## 🧪 Validación y errores

Gracias a Pydantic, si un cliente envía un payload incompleto o con tipos incorrectos, la API responde con un error 422.

Ejemplo: enviar un entero en lugar de un string en `/analyze`:

```json
{
  "text": 12345
}
```

Respuesta (simplificada):

```json
{
  "detail": [
    {
      "loc": ["body", "text"],
      "msg": "Input should be a valid string",
      "type": "string_type"
    }
  ]
}
```

Este comportamiento es estándar de FastAPI/Pydantic y ayuda a que el contrato sea explícito.

---

## 🌐 Documentación interactiva (OpenAPI)

FastAPI genera automáticamente documentación en:

- `GET /docs` – Swagger UI.
- `GET /redoc` – ReDoc.

Desde ahí se pueden ver:

- Los modelos (schemas).
- Ejemplos de requests/responses.
- Probar endpoints manualmente.

Esto es útil tanto para el equipo de frontend como para QA o revisores técnicos de la prueba.

---

## 🔐 CORS y consumo desde frontend

Para permitir que el frontend (servido desde S3 con un dominio distinto) consuma la API, se habilitó CORS globalmente en `app/main.py`:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # en producción se limitaría a dominios concretos
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Esto garantiza que:

- Los preflight `OPTIONS` realizados por el navegador se atiendan correctamente.
- El frontend pueda hacer `fetch()` a `/health`, `/info`, `/analyze`, `/analyze/password` sin errores de CORS.

---

## ✅ Resumen del contrato

- El contrato de la API está definido explícitamente mediante modelos Pydantic.
- Los endpoints son pequeños, claros y fáciles de probar.
- La documentación OpenAPI generada por FastAPI refleja fielmente estos modelos.
- Los errores por payload inválido son consistentes gracias a la validación automática.
- La API está preparada para ser consumida de forma segura desde un frontend en otro dominio gracias a CORS.
