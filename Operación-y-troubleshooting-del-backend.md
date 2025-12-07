Esta página describe aspectos prácticos de **operación**, monitoreo básico y **troubleshooting** del backend `microservice-api` una vez desplegado en AWS como Lambda detrás de API Gateway.

---

## 👀 Dónde observar el comportamiento del backend

Una vez desplegada la Lambda, las fuentes principales de observabilidad son:

1. **CloudWatch Logs**
2. **Respuesta de los endpoints (salud y errores)**
3. **GitHub Actions (logs de CI)**

---

## 1️⃣ CloudWatch Logs

Cada ejecución de la Lambda genera logs en **AWS CloudWatch**:

- Grupo de logs típico:
  ```text
  /aws/lambda/devops-text-toolkit-api-dev
  ```
- Dentro, se crean streams por instancia/tiempo de ejecución.

### Cómo usarlos

- Ver trazas de errores de tiempo de ejecución (tracebacks de Python).
- Ver logs de FastAPI si se configura logging adicional.
- Comprobar si la Lambda está siendo invocada (APIGW → Lambda).

---

## 2️⃣ Endpoints de salud y diagnóstico

La API expone endpoints que ayudan a verificar rápidamente el estado:

### `GET /health`

- Respuesta esperada:

  ```json
  { "status": "ok" }
  ```

- Útil para:
  - Comprobar conectividad API Gateway → Lambda.
  - Checks básicos desde el frontend o herramientas externas (curl, Postman).

### `GET /info`

- Devuelve metadatos como:

  ```json
  {
    "service": "devops-text-toolkit-api",
    "version": "1.0.0",
    "environment": "dev"
  }
  ```

- Útil para:
  - Validar qué versión está desplegada.
  - Verificar que la configuración (`APP_ENV`) es la esperada.

---

## 3️⃣ Errores típicos y cómo solucionarlos

### 🔴 1. Error: `Internal Server Error` desde API Gateway (500)

**Síntomas:**

- Desde el navegador o curl: `{"message": "Internal Server Error"}`.
- En CloudWatch:
  - Traceback de Python.
  - Errores de importación o ejecución.

**Causas frecuentes:**

- Falta una dependencia en el ZIP (no se instaló en `build/`).
- Error en el código de negocio (excepción no controlada).
- Cambios en modelos que no se reflejaron en el frontend.

**Pasos para debug:**

1. Mirar CloudWatch Logs de la función.
2. Reproducir el error en local (usando los mismos datos).
3. Corregir código y/o dependencias.
4. Regenerar `backend.zip` y volver a desplegar vía Terraform.

---

### 🔴 2. Error: `Unable to import module 'main'` o similar

**Síntomas:**

- Mensaje tipo:
  ```text
  Runtime.ImportModuleError: Unable to import module 'main'
  ```
- O `No module named 'app'`.

**Causas frecuentes:**

- El ZIP no contiene `main.py` en la raíz.
- Falta el paquete `app/` dentro del ZIP.
- Estructura del build incorrecta (por ejemplo, se empaquetó desde el directorio incorrecto).

**Solución:**

1. Revisar el contenido de `backend.zip` (abrirlo y verificar):
   - Que exista `main.py` en la raíz.
   - Que exista el directorio `app/` con el código de la API.
2. Verificar que el handler configurado en Terraform/Lambda es:
   - `app.main.handler` o `main.handler` (según el bridge).
3. Asegurarse de ejecutar el script de build desde la raíz del proyecto.

---

### 🔴 3. Error de CORS / `Failed to fetch` desde el frontend

**Síntomas:**

- En consola del navegador: `Failed to fetch`.
- En pestaña Network:
  - Peticiones `OPTIONS` con código 405/500.
  - Preflight fallando.

**Causa:**

- CORS no configurado adecuadamente en FastAPI.
- El navegador hace un preflight `OPTIONS` y la API no lo maneja.

**Solución:**

- Confirmar que en `app/main.py` está configurado `CORSMiddleware`:

  ```python
  from fastapi.middleware.cors import CORSMiddleware

  app.add_middleware(
      CORSMiddleware,
      allow_origins=["*"],
      allow_credentials=True,
      allow_methods=["*"],
      allow_headers=["*"],
  )
  ```

- Verificar que el frontend llama a la URL correcta (`VITE_API_URL` / `API_URL_DEV`).

---

### 🔴 4. Errores de validación (422) desde FastAPI

**Síntomas:**

- Respuestas tipo 422 con cuerpo `{"detail": [...]}`.
- Frontend no ve los datos esperados.

**Causa:**

- Payload enviado por el cliente no coincide con el modelo Pydantic.
- Ejemplo: enviar `{ "text": 123 }` en lugar de `{ "text": "..." }`.

**Solución:**

- Revisar modelos en `app/models.py`.
- Alinear el payload que envía el frontend con lo que la API espera.
- Usar `/docs` para probar manualmente la API y ver la forma correcta del request.

---

## 4️⃣ Uso de logs en desarrollo

Aunque el foco es Lambda, también es útil loggear en local:

```python
import logging

logger = logging.getLogger(__name__)

@app.post("/analyze")
def analyze_text(payload: AnalyzeTextRequest):
    logger.info("Analizando texto de longitud %d", len(payload.text))
    ...
```

- En local, los logs aparecerán en la consola al correr `uvicorn`.
- En Lambda, si se configuran loggers, los mensajes aparecerán en CloudWatch.

---

## 5️⃣ Buenas prácticas operativas

- **Métricas básicas**:
  - Número de invocaciones (CloudWatch metrics).
  - Latencia media de la Lambda.
  - Errores 5xx desde API Gateway.

- **Alertas (futuras mejoras)**:
  - Alarmas en CloudWatch cuando:
    - La tasa de errores supera un umbral.
    - La latencia se dispara.

- **Versionado**:
  - Mantener una variable de versión (`APP_VERSION`) y exponerla en `/info`.
  - Permite saber exactamente qué código está corriendo.

- **Pruebas antes de desplegar**:
  - Nunca generar `backend.zip` ni desplegar si el CI está rojo.
  - Considerar que el paso de build de ZIP podría automatizarse en un job de CI/CD específico.

---

## ✅ Resumen

- La operación del backend se apoya en:
  - Endpoints de salud (`/health`, `/info`).
  - Logs en CloudWatch.
  - Pipelines de CI que previenen introducir errores evidentes.
- Los errores habituales (CORS, imports, dependencias) tienen causas claras y pasos de corrección definidos.
- El servicio está preparado para ser observable y depurable tanto en local como en AWS.
