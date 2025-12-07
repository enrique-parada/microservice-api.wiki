Esta página explica cómo se empaqueta el backend `microservice-api` para ejecutarse en **AWS Lambda**, el rol del script `build_lambda_zip.sh`, y cómo se integra este artefacto con el repositorio de infraestructura (`infra-terraform`).

---

## 🎯 Objetivo del empaquetado

Lambda no entiende de repositorios Git, solo de:

- Un **ZIP** con código fuente + dependencias (en el caso de runtimes como Python).
- Un **handler** definido como `<módulo>.<función>`.

El objetivo del empaquetado es generar un archivo:

```text
backend.zip
```

que contenga:

- El paquete `app/` (código FastAPI).
- El archivo `main.py` (bridge para Lambda).
- Todas las dependencias instaladas (FastAPI, Mangum, etc.).

Este ZIP es el que Terraform sube a Lambda.

---

## 🧰 Script de empaquetado: `build_lambda_zip.sh`

El script de build se encuentra en:

```text
microservice-api/scripts/build_lambda_zip.sh
```

Su flujo típico es:

1. Crear un directorio temporal de build.
2. Instalar las dependencias de `requirements.txt` en ese directorio.
3. Copiar el código fuente (`app/` y `main.py`).
4. Comprimir todo en `backend.zip` en la raíz del proyecto.

Ejemplo de script simplificado:

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
BUILD_DIR="${ROOT_DIR}/build"
ZIP_FILE="${ROOT_DIR}/backend.zip"

rm -rf "${BUILD_DIR}"
mkdir -p "${BUILD_DIR}"

echo "Instalando dependencias en ${BUILD_DIR}..."
pip install --upgrade pip
pip install -r "${ROOT_DIR}/requirements.txt" -t "${BUILD_DIR}"

echo "Copiando código fuente..."
cp -r "${ROOT_DIR}/app" "${BUILD_DIR}/app"
cp "${ROOT_DIR}/main.py" "${BUILD_DIR}/main.py"

echo "Creando ZIP ${ZIP_FILE}..."
cd "${BUILD_DIR}"
zip -r "${ZIP_FILE}" .

echo "Limpieza de build..."
cd "${ROOT_DIR}"
rm -rf "${BUILD_DIR}"

echo "Listo. Artefacto generado: ${ZIP_FILE}"
```

> Nota: El script real puede variar ligeramente, pero la idea es equivalente.

---

## 📦 Contenido esperado de `backend.zip`

Si se inspecciona el ZIP, debería contener algo como:

```text
app/
  __init__.py
  main.py
  config.py
  models.py
main.py
fastapi/
mangum/
pydantic/
... (otras dependencias)
```

Lambda descomprime esto en su runtime y luego ejecuta el handler definido.

---

## 🔗 Relación con `main.py` (bridge)

El archivo `main.py` en la raíz del proyecto actúa como puente:

```python
from app.main import handler  # noqa: F401
```

Esto permite configurar el handler de Lambda como:

- `app.main.handler` (directo al módulo dentro de `app`), o
- `main.handler` (módulo raíz), según se defina en Terraform.

Tener el bridge simplifica la configuración de Lambda y oculta la estructura interna si fuese necesario.

---

## 🌩️ Integración con Terraform (`infra-terraform`)

El repositorio de infraestructura (`infra-terraform`) contiene:

- Un directorio `artifacts/`.
- Las definiciones de módulos que usan el artefacto `backend.zip`.

Flujo típico de integración:

1. En `microservice-api`:

   ```bash
   source .venv/bin/activate
   ./scripts/build_lambda_zip.sh
   ```

2. Copiar el ZIP al repo de infra:

   ```bash
   cp backend.zip ../infra-terraform/artifacts/backend.zip
   ```

3. En `infra-terraform/envs/dev/main.tf`, el módulo de Lambda referencia ese ZIP:

   ```hcl
   module "lambda_api" {
     source = "../../modules/lambda_api"

     function_name   = "devops-text-toolkit-api-dev"
     handler         = "app.main.handler"
     runtime         = "python3.12"
     lambda_filename = "${path.module}/../artifacts/backend.zip"
     app_env         = "dev"
   }
   ```

4. Aplicar cambios de infraestructura:

   ```bash
   cd ../infra-terraform/envs/dev
   terraform init      # si aún no se ha hecho
   terraform apply
   ```

Terraform detectará que el ZIP ha cambiado y actualizará la Lambda en AWS.

---

## 🚀 Flujo completo de despliegue del backend

Resumiendo el ciclo completo desde código a Lambda:

1. **Desarrollo y pruebas en backend**
   - Se implementan cambios en `microservice-api`.
   - Se ejecutan tests (`pytest`) y se valida el CI (`tests`, `lint`, `security`).

2. **Empaquetado**
   - Se genera `backend.zip` con `./scripts/build_lambda_zip.sh`.

3. **Entrega a infraestructura**
   - Se copia `backend.zip` al repo `infra-terraform` (carpeta `artifacts/`).

4. **Despliegue mediante Terraform**
   - En `infra-terraform/envs/dev`, se ejecuta:
     - `terraform plan` para ver cambios.
     - `terraform apply` para actualizar la Lambda.

5. **Publicación de la API**
   - API Gateway ya está configurado por Terraform para apuntar a esa Lambda.
   - La URL se obtiene con:

     ```bash
     terraform output api_url
     ```

---

## 🧪 Verificación post-despliegue

Después de un `terraform apply` exitoso:

1. Obtener URL de la API:

   ```bash
   terraform output api_url
   ```

2. Probar los endpoints directamente:

   ```bash
   API_URL=$(terraform output -raw api_url)

   curl "$API_URL/health"
   curl "$API_URL/info"

   curl -X POST "$API_URL/analyze"      -H "Content-Type: application/json"      -d '{"text": "Hola DevOps 123"}'
   ```

3. Verificar que el frontend, al apuntar a esa URL (mediante `VITE_API_URL`), puede consumir la API sin errores (gracias a CORS y a la integración Lambda/APIGW).

---

## ✅ Beneficios del enfoque

- **Separación de responsabilidades**:
  - El backend se encarga del código y tests.
  - La infraestructura se encarga del despliegue y wiring.

- **Reproducibilidad**:
  - El mismo `backend.zip` puede ser desplegado en distintos entornos (`dev`, `stage`, `prod`) apuntando a distintos módulos de Terraform.

- **Control de cambios**:
  - Cualquier actualización a la Lambda pasa por:
    - CI del backend.
    - Terraform plan/apply (con cambios auditables en el código de infra).

- **Escalabilidad**:
  - Este patrón se puede replicar para otros microservicios empaquetados como Lambdas independientes.
