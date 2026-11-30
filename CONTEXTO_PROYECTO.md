# Contexto del proyecto — UrbanPulse (Equipo 3)

> Generado a partir del contenido real del repositorio (README, ADRs, workflows, `package.json`, Terraform, CI).
> Los puntos marcados con **[COMPLETAR]** dependen de tu experiencia personal y no se pueden deducir del código.

## 1. Descripción

**UrbanPulse** es una plataforma de movilidad y seguridad vial urbana (Lima, Perú). Combina reportes ciudadanos, datos de tráfico en tiempo real y estadísticas históricas de siniestros para:

- Que los **ciudadanos** reporten incidentes (texto + imagen + ubicación), consulten el estado del tráfico y reciban **alertas cercanas** a su ubicación.
- Que los **operadores** gestionen incidentes, asignen **cuadrillas/operativos por zona**, vean KPIs y un **panel de riesgo predictivo**.
- Clasificar automáticamente los reportes con **IA (LLM)**, responder preguntas en lenguaje natural con un **chatbot RAG** (conocimiento vial) y predecir el **riesgo vial por zona** con un modelo de ML.

**Objetivo:** pasar de un registro manual y reactivo de incidentes a una operación **basada en datos y prevención**, con trazabilidad, seguridad (DevSecOps) y calidad certificada (SLA).

## 2. Arquitectura

Flujo general: **Frontend (microfrontends) → n8n (webhooks / orquestación) → Neon PostgreSQL (+pgvector/PostGIS) → LLM / API de riesgo (ML)**.

| Capa | Descripción |
|---|---|
| **Frontend** | Arquitectura de **microfrontends con Module Federation**: un *host* (`src/frontend`) que carga 8 remotes (`mf-*`) vía `remoteEntry.js`. Contrato host↔remotes documentado y testeado. |
| **Backend** | **n8n** como backend de bajo código: cada endpoint es un webhook `/webhook/urbanpulse/...` (auth, chat, reportes, KPIs, alertas, operativos, eventos…). No hay servidor Express/Nest. Más una **API FastAPI de inferencia** para el modelo de riesgo. |
| **Base de datos** | **PostgreSQL en Neon** (prod/staging) con **pgvector** (RAG) y **PostGIS** (índices espaciales GIST). Local: contenedor Postgres con Docker. |
| **APIs / servicios** | TomTom (mapas y tráfico), LLM (Gemini/Groq; hay un mock por palabras clave en la PoC), MLflow en DagsHub (experimentos y registro de modelos), datos abiertos ONSV/SUTRAN (siniestros). |
| **Autenticación** | Token propio firmado **HMAC-SHA256** (`base64url(payload).firma`, vigencia 12 h, secreto `N8N_AUTH_SECRET`), enviado como `Authorization: Bearer`. Subworkflow *Validar token* con roles `ciudadano` / `operador` (contrato C1, `docs/AUTH_TOKEN_CONTRACT.md`). |
| **Eventos** | Arquitectura basada en eventos (ADR-015): enrutador `POST /urbanpulse/eventos`, tabla `eventos`, idempotencia por `id`, reproceso horario de fallidos. Eventos: `reporte.creado`, `reporte.estado_cambiado`, `n8n.flujo_fallido`, `modelo.deriva_detectada`. |
| **Infraestructura** | **AWS Lightsail** (contenedores: n8n prod, n8n staging, API de riesgo) + **Vercel** (9 proyectos) + **Neon** (BD) + **DagsHub** (MLflow). IaC con **Terraform**. |

Diagramas C4 y de despliegue: `docs/architecture/diagramas/` y SAD v4 en `docs/architecture/SAD_UrbanPulse_V4.docx`.

## 3. Stack tecnológico

### Frontend
- **Framework:** React 19 + Vite 8, Module Federation (`@module-federation/vite`, `@module-federation/runtime`).
- **Lenguaje:** JavaScript (JSX); TypeScript solo en los tests de Playwright.
- **Librerías principales:** `react-router-dom` 6, `@tanstack/react-query` 5, `lucide-react`, `@tomtom-international/web-sdk-maps`, `web-vitals`.
- **Gestión de estado:** React Query (estado de servidor) + React Context (`src/frontend/src/context`) + sesión compartida en `packages/shared` (singleton).
- **Estilos/UI:** Tailwind CSS 4 (`@tailwindcss/vite`), CSS por módulo.
- **Paquete compartido:** `packages/shared` (`@urbanpulse/shared`): `config`, `httpClient`, `session`, `capaCalor`.

### Backend
- **Framework:** n8n 2.45.4 (workflows JSON versionados en `src/n8n-workflows/production/`) + FastAPI 0.115 (API de inferencia, `ml/api`).
- **Lenguaje:** nodos Code de n8n (JavaScript) y Python 3 para ML.
- **Arquitectura:** orientada a eventos sobre webhooks; microservicio de ML separado.
- **ORM:** ninguno en n8n (SQL directo en nodos Postgres); SQLAlchemy 2 en los scripts de ML.
- **Autenticación:** token HMAC propio (ver sección 2).

### Base de datos
- **Motor:** PostgreSQL (Neon) + pgvector + PostGIS.
- **Herramientas:** `psql`, SQL linter en CI, conexión *pooled* de Neon para tráfico concurrente.
- **Migraciones:** SQL plano con prefijo de fecha en `database/migrations/` y datos iniciales en `database/seeders/` (`scripts/db-setup.ps1` los aplica).

### ML / IA
- scikit-learn (regresión logística, Gradient Boosting), pandas, Evidently (deriva), MLflow (DagsHub), `mlflow-skinny` en producción.
- Prompts versionados en `ia-ops/prompts/` con `prompt_registry.json`; evaluación con **promptfoo** y preguntas doradas para el RAG.

## 4. Herramientas utilizadas

- **IDE:** [COMPLETAR] (p. ej. VS Code).
- **Git:** GitHub, ramas por historia/tarea (`fix/ht-36-...`, `test/hu-11-t05-...`), Conventional Commits, PRs con plantilla y `CODEOWNERS`.
- **Repositorio:** `SergioAscurraPerez/Equipo3-UrbanPulse`.
- **Postman / Swagger:** colecciones Postman + **Newman** en CI (`postman/`), spec OpenAPI para ZAP (`.zap/urbanpulse-api.openapi.yaml`).
- **Docker:** `infrastructure/docker-compose.yml` (Postgres + n8n), Dockerfile de la API de ML, linter y escaneo Trivy.
- **CI/CD (GitHub Actions, ~25 workflows):** CI de frontend/backend/BD/infra/Terraform, validación de n8n, CodeQL (SAST), OWASP ZAP (DAST), Trivy, SBOM CycloneDX, Newman (regresión, robustez LLM, GeoJSON adversarial), Playwright, MLOps (pipeline, deriva, calidad de datos), RAG ingesta, health check AWS, certificación SLA.
- **Cloud:** AWS Lightsail, Vercel, Neon, DagsHub.
- **Pruebas:** Jest (frontend), Playwright + axe-core (E2E y accesibilidad), pytest + Great Expectations-style suites (MLOps), Newman.

## 5. Estructura del proyecto

```
.
├── src/
│   ├── frontend/            # Host de microfrontends (Vite, puerto 3000)
│   └── n8n-workflows/
│       ├── production/      # Workflows publicados (Central, Dashboard KPIs, alertas, operativos, event-router, RAG, riesgo…)
│       └── templates/       # Plantillas / pruebas
├── mf-auth/ mf-dashboard/ mf-mapa-urbano/ mf-chatbot/
├── mf-gestion-incidentes/ mf-historial-reportes/ mf-ajustes/ mf-panel-riesgo/   # Remotes
├── packages/shared/         # @urbanpulse/shared (config, httpClient, session)
├── database/                # migrations/ y seeders/
├── ml/                      # data/ (dataset), train/, api/ (FastAPI), monitoring/
├── ia-ops/
│   ├── prompts/             # Prompts + registry
│   ├── workflows/           # Copias de workflows n8n + tests
│   ├── tests/               # Playwright (E2E/a11y) + unit
│   ├── mlops-tests/         # Calidad de datos, sesgo, promptfoo, deriva
│   └── scripts/             # Monitoreo de deriva, promoción de modelo, etc.
├── infrastructure/          # docker-compose, Terraform (Lightsail + Vercel), templates de contenedores
├── postman/                 # Colecciones y entornos
├── scripts/                 # Verificación PoC, SLA, ZAP, guardrails, setup
├── security/                # Excepciones de Trivy
├── docs/                    # Contratos, ADRs, SAD, informes, guías de seguridad
└── .github/                 # Workflows, plantillas, SECURITY.md, dependabot
```

## 6. Funcionalidades principales

- **Reporte ciudadano** con descripción, imagen y geolocalización; clasificación automática de tipo, gravedad y prioridad (LLM).
- **Login / registro / recuperación de contraseña** con roles ciudadano y operador.
- **Mapa urbano** (TomTom) con tráfico, siniestros ONSV/SUTRAN y capa de calor.
- **Dashboard de KPIs** y **KPIs de operativos**.
- **Chatbot** con consulta en lenguaje natural (NLQ) y **RAG** sobre conocimiento vial, con historial de conversaciones por usuario.
- **Historial de reportes** y resolución de reportes; estado `en proceso`.
- **Gestión de incidentes y operativos por zona**: agrupación por zona, cuadrillas, asignación (ADR-016).
- **Alertas cercanas** al ciudadano dentro de la app (ADR-017).
- **Panel de riesgo predictivo** por zona con ranking y tarjeta del modelo.
- **Estado de la plataforma** (health webhook) y registro de despliegues.
- **Eventos de dominio** con reproceso y suscriptores (Service Desk ante fallos de n8n o deriva del modelo).
- **MLOps:** entrenamiento, registro en MLflow, promoción champion/challenger, monitoreo de deriva y re-entrenamiento automático.

## 7. Decisiones técnicas importantes

| Decisión | Por qué |
|---|---|
| **Microfrontends con Module Federation** | Equipos trabajando en paralelo, despliegues independientes por módulo en Vercel; `react`, `react-query` y `@urbanpulse/shared` como *singleton* para compartir sesión y evitar duplicados. |
| **n8n como backend** | Velocidad de entrega en un proyecto académico/sprints cortos; orquestación visual, webhooks y llamadas a LLM sin servidor propio. Workflows exportados a JSON y versionados en Git. |
| **Eventos sobre n8n + Neon (ADR-015)** | Desacoplar productores y consumidores a costo $0; se descartaron SQS, EventBridge y Redis por costo/operación (volumen bajo, Lightsail con poca memoria). Entrega *al menos una vez* + idempotencia por `id`. |
| **Token HMAC propio con subworkflow de validación** | Sin servicio externo de identidad; validación centralizada y reutilizable por rol; el usuario siempre sale del token, nunca del cuerpo. |
| **Neon + pgvector + PostGIS** | Un solo motor para datos relacionales, vectores (RAG) y consultas espaciales; *pooler* para evitar agotar conexiones. |
| **Zona = punto de monitoreo TomTom** (dataset de riesgo) | Permite *join* espacial directo con siniestros ONSV; `siniestros_sutran` se excluyó por no estar geocodificado. |
| **Heurístico se mantiene sobre modelos entrenados** | Ningún modelo superó al heurístico (F1-macro 0.332) por señal débil; el modelo se registra como `challenger` con `supera_heuristico=False` y no se promueve. |
| **API de ML con `mlflow-skinny` y modelo horneado en la imagen** | Menor superficie de CVEs y arranque sin consultar MLflow/BD en cada petición; respaldo heurístico en n8n (timeout 3 s). |
| **Rol de BD mínimo para predicciones** | La API expuesta solo puede `INSERT` en `prediccion_riesgo`. |
| **Terraform solo administra servicios** | Las imágenes las despliega GitHub Actions; MLflow y Neon quedan fuera de IaC. |
| **DevSecOps como parte del pipeline** | SAST, DAST, Trivy, SBOM, auditoría de producción y guardrails de IA para detectar problemas antes de producción. |

## 8. Comandos importantes

```bash
# Infraestructura local (Postgres + n8n)
cd infrastructure && docker-compose up -d

# Aplicar una migración
docker exec -i urbanpulse-db psql -U urban_admin -d urbanpulse_db \
  < database/migrations/20260814000001_create_reports_table.sql

# Host del frontend (puerto 3000) y un remote
cd src/frontend && npm install && npm run dev
cd mf-dashboard && npm install && npm run dev

# Calidad frontend
npm run lint
npm test            # Jest (src/frontend)
npm run build

# E2E / accesibilidad (Playwright)
cd ia-ops/tests && npm install && npx playwright test

# Verificar la PoC desplegada
node scripts/verify-poc-deployment.js

# ML
python ml/data/build_dataset.py --fecha-corte 2025-03-31
python ml/train/train.py
uvicorn ml.api.main:app --reload --port 8000

# Pruebas de MLOps / workflows
cd ia-ops/mlops-tests && pytest
cd ia-ops/workflows && pytest

# Terraform
cd infrastructure/terraform && terraform init && terraform plan
```

## 9. Variables de entorno / configuración

Ver `.env.example` (nunca subir `.env`). Solo nombres, sin valores secretos:

| Variable | Uso |
|---|---|
| `POSTGRES_USER`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT` | BD local (el password va en `.env`). |
| `N8N_AUTH_SECRET` | Firma de tokens de sesión (HMAC-SHA256). |
| `GEMINI_API_KEY`, `GROQ_API_KEY` | LLM (opcionales: sin ellas se usa el mock). |
| `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD` | Conexión directa a Neon para verificación. |
| `FRONTEND_URL`, `N8N_WEBHOOK_URL` | Verificación end-to-end de la PoC. |
| `TE_TOMTOM_API_KEY` | Mapas TomTom (Vercel, sensible). |
| `TE_N8N_BASE_URL`, `TE_N8N_*_URL` | URLs de webhooks de n8n que consume el frontend (prefijo `TE_`/`VITE_`). `TE_N8N_BASE_URL` es obligatoria en el build de producción del host. |
| `VITE_N8N_BASE_URL`, `VITE_IS_STAGING` | Apuntan el entorno Preview al n8n de staging. |
| `PREDICCION_DB_URL` | Connection string *pooled* del rol de solo-inserción para `prediccion_riesgo`. |
| `MLFLOW_TRACKING_URI/USERNAME/PASSWORD` | MLflow en DagsHub. |
| `N8N_ENCRYPTION_KEY`, `DB_POSTGRESDB_POOL_SIZE` | Configuración de n8n en Lightsail (pool en 10). |
| `NODE_FUNCTION_ALLOW_BUILTIN=crypto`, `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, `N8N_CORS_ALLOWED_ORIGINS` | Ajustes de n8n necesarios para el token y CORS. |

Guías: `docs/VERCEL_PRODUCTION_KEYS_HARDENING.md`, `docs/ROTACION_DE_CLAVES.md`, `docs/CORS_WEBHOOKS.md`.

## 10. Cómo ejecutar el proyecto (local)

1. Clonar el repositorio y crear `.env` a partir de `.env.example`.
2. Levantar infraestructura: `cd infrastructure && docker-compose up -d` (n8n en `http://localhost:5678`, Postgres en `localhost:5432`).
3. Aplicar migraciones (y seeders) de `database/` al contenedor `urbanpulse-db` (o `scripts/db-setup.ps1` en Windows).
4. En n8n: crear la cuenta local, crear la credencial Postgres **`Postgres UrbanPulse`**, importar los workflows de `src/n8n-workflows/production/` y pulsar **Publish** en cada uno (sin publicar, el webhook no escucha y el navegador muestra error de CORS).
5. Levantar el host y los remotes que necesites (`npm install && npm run dev` en `src/frontend` y en cada `mf-*`; en Windows `scripts/start-frontend.ps1` levanta host + dashboard + mapa). Host en `http://localhost:3000`.
6. (Opcional) Levantar la API de riesgo: `uvicorn ml.api.main:app --port 8000` con el modelo exportado.
7. Probar: abrir el host, iniciar sesión, enviar un reporte y revisar `reports` en la BD.

## 11. Problemas encontrados y soluciones

Registrados en el repositorio (`docs/`, `README`, `infrastructure/README.md`):

| Problema | Causa | Solución |
|---|---|---|
| CORS o "webhook not registered" al llamar a n8n | El workflow no estaba publicado (n8n ya no usa el toggle *Active*) | Pulsar **Publish** en el editor. |
| El mapa dejaba peticiones colgadas y el navegador reportaba falta de `Access-Control-Allow-Origin` (ejecución 8599) | n8n abría solo 2 conexiones a su BD; con 5–6 webhooks simultáneos se agotaba la espera de 20 s y n8n respondía error sin cabeceras CORS. Además Neon (sa-east-1) y el contenedor (us-east-1) suman latencia | `DB_POSTGRESDB_POOL_SIZE=10`. |
| Agotamiento de conexiones al compute de Neon | Tráfico concurrente con conexión directa | Usar el endpoint `-pooler` y límites de conexión por rol (migraciones `...limitar_conexiones...`). |
| Deploy "verde" en Vercel pero sin llamadas a n8n | La variable `TE_N8N_BASE_URL` se incrusta en el JS al compilar y faltaba | Plugin Vite que falla el build de producción si falta. |
| Specs de Playwright en rojo tras cambiar el menú y el chat | Selectores desactualizados | Ajuste de selectores (HT-37 T03). |
| Modelos de riesgo no superan al heurístico | Señal débil (99 %+ clase "bajo"), pocas features | Se documentó, se registró como `challenger` y se dejó pendiente enriquecer el dataset (tendencia de 2–4 semanas). |
| Predicciones subestiman el riesgo reciente | Rezago de carga de ONSV desde abril 2025 | Fecha de corte 2025-03-31 y aviso al equipo antes de desplegar la API. |
| `siniestros_sutran` sin geocodificar (0/8079) | Solo trae kilómetro y código de vía | Se excluyó del dataset; mejora pendiente (referenciación lineal con MTC). |
| CORS demasiado abierto en webhooks de Central | Configuración permisiva | Restringido (HT-36 T02, `docs/CORS_WEBHOOKS.md`). |
| Memoria al límite en Lightsail (n8n) | Plan `micro` | Brecha conocida documentada en SAD v4; staging se deshabilita cuando no se usa. |

**[COMPLETAR]** Añade aquí los errores que viviste tú personalmente (en tu parte del proyecto) y cómo los resolviste.

## 12. Aprendizajes

Temas que el proyecto demuestra (ajusta a lo que realmente aprendiste tú):

- **Microfrontends con Module Federation:** singletons compartidos, contrato host↔remotes, despliegue independiente.
- **Orquestación con n8n:** webhooks, subworkflows, Execute Workflow, CORS, versionado de workflows en Git.
- **Arquitectura basada en eventos:** sobre común, idempotencia, entrega al menos una vez, reproceso.
- **Seguridad:** tokens firmados con HMAC, control por roles, rotación de claves, CORS/CSP, mínimos privilegios en BD.
- **DevSecOps:** SAST (CodeQL), DAST (ZAP), Trivy, SBOM, guardrails de IA, auditoría en producción.
- **Calidad:** Playwright + axe-core (accesibilidad), Newman, pruebas adversariales (GeoJSON, robustez del LLM), certificación de SLA.
- **MLOps:** dataset reproducible (hash SHA-256), MLflow, champion/challenger, detección de deriva con Evidently, re-entrenamiento automático.
- **RAG y prompting:** pgvector, preguntas doradas, evaluación con promptfoo, prompt registry.
- **Infraestructura como código:** Terraform con Lightsail y Vercel, CI/CD con GitHub Actions.
- **Trabajo en equipo:** historias/tareas (HU/HT), ADRs, contratos entre equipos, PRs y revisión.

**[COMPLETAR]** Tu rol y qué aprendiste tú en concreto.
