# 873studio

Plataforma SaaS multi-tenant para negocios de **belleza y bienestar**: agenda inteligente, landing page pública por negocio, bot de WhatsApp con IA y panel de administración.

## Arquitectura

| App | Puerto | Descripción |
| --- | --- | --- |
| `api` | 3001 | Backend NestJS + TypeORM + PostgreSQL + Redis/BullMQ |
| `web` | 3000 | Landing pública y marketplace (`/p/[slug]` por negocio) |
| `dashboard` | 3002 | Panel de administración del negocio |
| PostgreSQL | 15432 | Base de datos (docker) |
| Redis | 6379 | Colas de WhatsApp (docker) |

Monorepo con **pnpm workspaces** + **Turbo**.

## Requisitos

- Node.js ≥ 18 (probado con v24)
- pnpm ≥ 8
- Docker (para PostgreSQL y Redis)

## Puesta en marcha

```bash
# 1. Instalar dependencias
pnpm install

# 2. Levantar infraestructura (PostgreSQL + Redis)
pnpm dev:infra

# 3. Copiar variables de entorno
copy .env.example api/.env   # y ajusta según tu entorno
# Nota: por defecto la API conecta a localhost:15432 (postgres) y localhost:6379 (redis)

# 4. Crear la base de datos (una vez)
docker exec -it 873studio-db psql -U 873studio -c "CREATE DATABASE 873studio;"

# 5. Sembrar datos de demostración (idempotente)
pnpm dev:seed

# 6. Ejecutar todo el stack en dev
pnpm dev
```

Credenciales de demostración:

| Rol | Email | Contraseña |
| --- | --- | --- |
| Admin | `admin@labarberiapremium.com` | `873studio123` |
| Cliente | `cliente@demo.com` | `cliente123` |

Negocio demo: `la-barberia-premium` → página pública en `http://localhost:3000/p/la-barberia-premium`.

## Scripts principales

| Comando | Descripción |
| --- | --- |
| `pnpm dev` | Inicia API + web + dashboard en paralelo (Turbo) |
| `pnpm dev:infra` | Levanta PostgreSQL y Redis con Docker |
| `pnpm dev:seed` | Seed idempotente con datos demo |
| `pnpm dev:api` / `dev:web` / `dev:dashboard` | Un solo servicio |
| `pnpm build` | Compila todos los workspaces |
| `pnpm test` | Ejecuta todos los tests |
| `pnpm lint` / `pnpm typecheck` | Calidad de código |

## Configuración por entorno (`.env` en `api/`)

```dotenv
PORT=3001
DB_HOST=localhost
DB_PORT=15432
DB_USER=873studio
DB_PASS=873studio
DB_NAME=873studio
JWT_SECRET=cambia-este-secreto
REDIS_HOST=localhost
REDIS_PORT=6379
PUBLIC_BASE_URL=http://localhost:3000
STORAGE_DRIVER=local
STORAGE_PATH=./storage
STORAGE_BASE_URL=http://localhost:3001/storage
```

En `apps/web/.env.local` (opcional):

```dotenv
NEXT_PUBLIC_SITE_URL=http://localhost:3000   # para canonical, OpenGraph, sitemap y robots
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_DASHBOARD_URL=http://localhost:3002
```

### Chatbot (sin WhatsApp API)

La plataforma **no usa la API de WhatsApp (Meta)**. El chatbot entrega el mensaje con un
**resumen estructurado de la conversación**, tanto desde la plataforma (`873studio`) como
desde cada empresa registrada con su propio bot (contexto RAG con sus servicios,
profesionales, horario y citas).

```bash
# Bot de la plataforma
POST /whatsapp/chat
{ "mensaje": "¿Qué es 873studio?" }

# Bot de una empresa (por slug)
POST /whatsapp/chat
{ "slug": "la-barberia-premium", "mensaje": "¿A qué hora abren?",
  "historial": [{ "rol": "bot", "texto": "¡Hola!" }] }
```

Respuesta: `{ bot, respuesta, resumen, sugerencia, proveedor }`.

Sin `AI_API_KEY` el bot responde con el proveedor **mock** (determinista). Con
`AI_API_KEY` usa Claude (Anthropic) y genera resúmenes estructurados en JSON.

- Chat: `POST /whatsapp/chat`
- Encolar mensajes internos: `POST /whatsapp/encolar` (requiere token de acceso)
- Conversaciones del bot de una empresa: `GET /whatsapp/conversaciones?empresaId=` (requiere token)

Cada conversación (con su resumen) se **persiste** por empresa + cliente y queda visible en el
panel (`/panel/bot`) para que el negocio revise qué preguntan sus clientes.

## Funcionalidades

- **Landing pública por negocio** (`/p/[slug]`): servicios, profesionales, logo/portada, reserva en línea y cancelación de citas.
- **Reservas con validación de disponibilidad**: respeta el horario de atención configurado, la duración del servicio y evita solapamientos por profesional. El formulario público muestra los **huecos libres** seleccionables.
- **Notificación por WhatsApp** al negocio cuando llega una reserva (vía cola BullMQ).
- **Bot de chat con IA** (RAG sobre servicios, profesionales, citas, horario y **documentos
  subidos por el negocio**) que entrega respuestas y **resúmenes estructurados de la
  conversación**, tanto del bot de la plataforma como del bot de cada empresa.
- **Documentos RAG** (`/panel/documentos`): el negocio sube archivos de texto (txt/md/csv) y
  el bot los usa como contexto para responder.
- **Reseñas de clientes** (`/p/[slug]`): los clientes puntúan y comentan su experiencia; el
  negocio las modera desde `/panel/resenas`, recibe un **aviso por WhatsApp** al publicarse y
  ve el promedio y las pendientes en el resumen del panel.
- **Panel de administración**: resumen con próximas citas, gestión de citas (estado y reprogramación), servicios y profesionales (crear/editar/activar), perfil de la empresa con horarios, cambio de contraseña y **conversaciones del bot IA** (`/panel/bot`).
- **i18n** español / inglés en landing y dashboard.
- **Multilenguaje de contenido**: etiquetas y metadatos traducidos según el idioma elegido.

## Notas de operación

- Al reconstruir los frontends (`pnpm build`) mientras los servidores `next start` están corriendo, el navegador puede recibir **errores de hidratación/chunks** porque el `BUILD_ID` quedó cacheado al arrancar. **Reinicia los servidores** tras un `pnpm build` (o usa `pnpm dev`, que no tiene este problema).
- El seed es **idempotente**: se puede ejecutar varias veces sin duplicar datos.