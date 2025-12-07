# CI/CD del backend

Esta página describe el pipeline de **CI/CD** del backend `microservice-api`, la estrategia de ramas aplicada en este repositorio y cómo se usan los checks de GitHub Actions para proteger las ramas principales.

---

## 🎯 Objetivo del pipeline

El objetivo del pipeline de CI/CD es garantizar que **todo cambio en el backend**:

- Pasa por **tests automáticos**.
- Cumple con reglas básicas de **calidad de código** (lint).
- Es revisado con un **análisis estático de seguridad**.
- Solo se integra en ramas protegidas (`develop`, `main`) mediante **Pull Requests** con CI en verde.

---

## 🧬 Desencadenantes (triggers)

El workflow principal está definido en:

```text
.github/workflows/ci.yml
```

Y se ejecuta cuando ocurre:

```yaml
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
```

Es decir:

- Cada **push** directo a `develop` o `main`.
- Cada **PR** cuya base sea `develop` o `main`.

En la práctica, los pushes directos a `develop`/`main` están restringidos por reglas de protección de ramas, por lo que el flujo real es:

1. Trabajo en `feature/*`.
2. PR → `develop`.
3. CI en la PR.
4. Merge si y solo si todos los checks pasan.

---

## 🧪 Jobs del pipeline

El workflow define tres jobs principales: `tests`, `lint` y `security`.

### 1. Job `tests` – pytest

Responsable de ejecutar la suite de tests automatizados.

Pseudocódigo del job:

```yaml
jobs:
  tests:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m venv .venv
          source .venv/bin/activate
          pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        env:
          PYTHONPATH: ${{ github.workspace }}
        run: |
          source .venv/bin/activate
          pytest -v
```

Características:

- Crea un entorno virtual en el runner.
- Instala solo dependencias de runtime (`requirements.txt`).
- Ejecuta `pytest` con verbosidad (`-v`).
- Falla el pipeline si algún test falla.

---

### 2. Job `lint` – Ruff

Responsable de revisar el estilo y ciertos errores típicos de Python.

Pseudocódigo:

```yaml
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies for lint
        run: |
          pip install --upgrade pip
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Ruff lint
        run: ruff check .
```

Detalles:

- Usa **Ruff** como herramienta de linting por su rapidez.
- Se instala desde `requirements-dev.txt`.
- Analiza todo el repo (`ruff check .`).
- Cualquier error de lint hace fallar el job.

Reglas particulares:

- En `main.py` (root) se usa `# noqa: F401` en el import del handler para indicar a Ruff que se trata de un import intencionalmente “no usado” necesario para AWS Lambda.

---

### 3. Job `security` – Bandit

Responsable de un análisis estático de seguridad básico.

Pseudocódigo:

```yaml
  security:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies for security
        run: |
          pip install --upgrade pip
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Bandit security scan
        run: bandit -r app -x tests
```

Detalles:

- Usa **Bandit** para analizar patrones de código potencialmente inseguros.
- Escanea recursivamente el directorio `app`.
- Excluye `tests` con `-x tests` para evitar falsos positivos en código de prueba.
- Cualquier vulnerabilidad marcada como alta severidad hace fallar el job.

---

## 🧱 Estrategia de ramas en este repo

El backend sigue una variante simple de **GitFlow**:

- `main`  
  Rama estable para releases / entregables.

- `develop`  
  Rama de integración donde se van uniendo las features.

- `feature/*`  
  Ramas de desarrollo para cambios aislados.

Ejemplos de ramas de feature:

- `feature/backend-cors`
- `feature/backend-static-analysis`
- `feature/password-analysis`

Flujo habitual:

1. Crear rama de feature desde `develop`:

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/nombre-feature
   ```

2. Desarrollar, commitear y pushear:

   ```bash
   git push -u origin feature/nombre-feature
   ```

3. Abrir PR → `develop`.
4. CI se ejecuta en la PR (tests + lint + security).
5. Revisar código y, si todo está en verde, hacer merge a `develop`.
6. Borrar la rama de feature (local y remota) para mantener el repo limpio:

   ```bash
   git branch -d feature/nombre-feature
   git push origin --delete feature/nombre-feature
   ```

---

## 🛡️ Protección de ramas (`develop` y `main`)

En GitHub se configuran **reglas de protección de ramas** (rulesets) para `develop` y `main` que incluyen:

- Prohibir **push directo** (solo merges vía PR).
- Requerir que los siguientes checks pasen antes de permitir el merge:
  - `tests`
  - `lint`
  - `security`
- Bloquear merges si hay revisiones solicitadas o comentarios pendientes (opcional).
- Opcionalmente, requerir aprobación de al menos 1 revisor.

Esto garantiza que:

- Ningún cambio llegue a `develop`/`main` sin pasar por:
  - Revisión humana.
  - Validación automática (tests + análisis estático).

---

## 🔄 Flujo de CI/CD resumido

1. **Desarrollador** hace cambios en `feature/*`.
2. Push → GitHub:
   - Se dispara CI (tests/lint/security) en la rama de feature.
3. Se abre una **Pull Request** hacia `develop`.
4. CI se ejecuta de nuevo sobre la PR:
   - Si algo falla → se corrige en la rama de feature y se repite.
   - Si todo pasa en verde → la PR puede mergearse.
5. Al hacer merge a `develop`:
   - La rama protegida se actualiza con código validado.
   - Opcionalmente, otros pipelines (infra) pueden desplegar la nueva versión de la API.

---

## 🚀 Relación con el despliegue

Aunque el pipeline de CI de este repo no realiza el `deploy` directo a AWS, sí es un **gate obligatorio** antes de que la infraestructura pueda actualizar la Lambda:

- El código que se empaqueta en `backend.zip` siempre ha pasado por:
  - tests (`pytest`)
  - lint (`ruff`)
  - análisis de seguridad (`bandit`)

La parte de **CD** (actualizar Lambda y API Gateway) se realiza desde el repo de infraestructura (`infra-terraform`), que referencia el ZIP generado a partir de este código.

---

## ✅ Beneficios del enfoque

- **Confianza** en que el backend que se despliega está probado y revisado.
- **Seguridad básica** gracias a Bandit y a políticas de PR bien definidas.
- **Mantenibilidad** al tener una estrategia clara de ramas y reglas de fusión.
- **Extensibilidad**: es sencillo añadir nuevos jobs (por ejemplo, coverage, CodeQL, SonarCloud) sin cambiar el flujo general.
