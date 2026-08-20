# Registro de Decisiones Técnicas - 873studio

Este documento registra todas las decisiones técnicas tomadas de forma autónoma por el equipo de desarrollo durante la construcción de la plataforma 873studio, conforme a las instrucciones del prompt maestro.

## Decisiones Tomadas Basadas en Respuestas del Usuario

### 1. Administrador de Paquetes
**Decisión:** pnpm  
**Justificación:** Mejor para monorepos con workspaces, instalación más rápida y menos duplicación de dependencias.

### 2. Autenticación
**Decisión:** NextAuth.js (Auth.js)  
**Justificación:** Solución madura para Next.js, soporta muchos proveedores de autenticación y se alinea con la recomendación del prompt.

### 3. Chatbot (sustituye a la integración de WhatsApp)
**Decisión (revisada):** NO se usa la API de WhatsApp Cloud (Meta). El chatbot envía el
mensaje con un **resumen estructurado de la conversación**, tanto desde la plataforma
(`873studio`) como desde cada empresa registrada con su propio bot (contexto RAG propio).
**Justificación:** El usuario corrigió la dirección inicial: la entrega de mensajes no debe
depender de la API de Meta. `WhatsAppService.enviarMensaje` opera en modo interno
(`modo: 'chatbot'`) sin llamadas externas; el flujo webhook queda como simulación de entrada
y la vía principal es `POST /whatsapp/chat`, que devuelve respuesta + resumen estructurado.

### 4. Módulo de IA (RAG)
**Decisión:** API de Anthropic Claude con capa de abstracción intercambiable  
**Justificación:** Aunque el usuario mencionó "gratuita pero actualizada", interpretamos esto como deseo de controlar costos manteniendo actualización. La API de Claude tiene un nivel gratuito y es la recomendación explícita del prompt. Diseñaremos una capa de abstracción para permitir futuras migraciones a otros proveedores (como modelos de código abierto mediante Ollama u otros servicios) si los costos se vuelven prohibitivos.

### 5. Almacenamiento de Objetos
**Decisión:** Capa de abstracción configurable (soportando tanto Cloudflare R2 como AWS S3)  
**Justificación:** El usuario mencionó estar actualmente en local pero planeando migrar a un VPS en Hostinger. Diseñaremos una capa de abstracción que permita cambiar entre proveedores de almacenamiento mediante variables de entorno, comenzando con almacenamiento local en desarrollo y preparando para producción en la nube.

### 6. Entorno de Producción
**Decisión:** Configuración Docker genérica adaptable a Hostinger o SiteGround VPS  
**Justificación:** El usuario mencionó considerar tanto Hostinger como SiteGround para planes VPS. Mantendremos nuestra configuración de Docker y docker-compose lo más genérica posible, evitando dependencias específicas de ningún proveedor de nube.

### 7. Datos Iniciales (Seed Data)
**Decisión:** Sí, crear datos de ejemplo que incluyan al menos un negocio de ejemplo (barbería) con servicios, profesionales y configuración básica  
**Justificación:** Facilitará pruebas y demostraciones locales durante el desarrollo.

### 8. Internacionalización
**Decisión:** Soporte multilingüe desde el inicio (MVP)  
**Justificación:** El usuario especificó que se requiere soporte multilingüe desde la versión mínima viable.

### 9. Accesibilidad
**Decisión:** WCAG 2.1 Nivel AA  
**Justificación:** Estándar legal en muchas jurisdicciones para sitios web públicos y asegura que la plataforma sea usable por el mayor número posible de personas.

## Próximos Pasos (Fase 0 - Setup)

Con estas decisiones documentadas, procederemos con:
1. Estructura de monorepo con Turborepo
2. Configuración de pnpm workspaces
3. Docker y docker-compose para entorno de desarrollo idéntico a producción
4. Configuración básica de base de datos PostgreSQL con Prisma
5. Autenticación básica con NextAuth.js
6. Linters (ESLint, Prettier) y configuración de TypeScript estricto
7. Inicialización de GitHub Actions para CI

## Fase 1 - Integración Frontend ↔ API (Completada)

> **Nota:** la base de datos se implementó con TypeORM (no Prisma) y la autenticación
> con JWT propios en NestJS (no NextAuth). Se documenta el estado real del repositorio.

### Estado actual de los servicios
- **PostgreSQL**: escucha en `localhost:15432` (BD `873studio`, sembrada con empresa,
  admin, 4 servicios y 2 profesionales).
- **Redis**: escucha en `localhost:6379` (listo para colas BullMQ).
- **API (NestJS)**: `http://localhost:3001` — endpoints `/auth`, `/empresas`,
  `/servicios`, `/profesionales`, `/citas`, `/usuarios`, `/health`; Swagger en `/api`.
- **Web (Next.js)**: `http://localhost:3000` — landing + marketplace + página pública `/p/:slug`.
- **Dashboard (Next.js)**: `http://localhost:3002` — login, registro y panel privado.

### Implementado en esta fase
1. **Dashboard conectado a la API**
   - `lib/api.ts` (cliente con JWT en `localStorage`) y `lib/types.ts`.
   - Login (`/auth/login`) con guardado de token y redirección a `/panel`.
   - Página de registro (`/auth/registro`).
   - Panel protegido con sidebar: Resumen, Citas, Servicios, Profesionales, Mi Empresa.
   - Creación de servicios y profesionales desde el panel.
   - Cambio de estado de citas desde el panel.
   - "Mi Empresa": consulta por id y creación de empresa.
2. **Web pública consumiendo la API**
   - Landing con hero, características, botón WhatsApp y marketplace de negocios.
   - Página pública `/p/:slug` con servicios, profesionales, botón WhatsApp y
     formulario de reserva en línea (crea cita vía `POST /citas`).
3. **API: endpoint aditivo** `GET /empresas/id/:id` para consultar la empresa del
   usuario autenticado.
4. **Corrección de configuración**: `NEXT_PUBLIC_API_URL` apunta a la raíz de la API
   REST (`http://localhost:3001`), ya que Swagger vive en `/api`.

### Pendiente para la siguiente fase
- Vinculación de cuentas nuevas a una empresa (asociación usuario→empresa).
- Edición del perfil de empresa desde el panel.
- Formulario de reserva dentro del panel (además del público).
- Módulo de IA (RAG con Anthropic) y agente de WhatsApp con resúmenes estructurados.
- Almacenamiento de objetos (capa de abstracción local/R2/S3).

## Fase 2 - Onboarding, Almacenamiento, IA y WhatsApp (Completada)

### Onboarding (usuario → empresa)
- Al crear una empresa (`POST /empresas` autenticado), el usuario pasa automáticamente
  a ser **ADMIN** y queda vinculado a ella (`empresaId`).
- `/usuarios/me` ahora devuelve el perfil real desde la BD (refleja rol y empresa).
- El JWT incluye `empresaId` en el payload.
- Dashboard: tras crear la empresa, se refresca el perfil y el panel queda operativo.
- `PATCH /empresas/:id` para editar el perfil (formulario en "Mi Empresa").

### Panel de citas
- Formulario de **nueva cita** en el panel (servicio, profesional, fecha, hora, cliente).

### Almacenamiento de objetos (`api/src/storage`)
- Interfaz `StorageDriver` con drivers **local** y **S3/R2** (AWS SDK v3).
- Selección por `STORAGE_DRIVER` (local | s3 | r2) con `STORAGE_*` env vars.
- `POST /storage/upload` (base64), `DELETE /storage` y `GET /storage/url/:key`.
- Archivos locales servidos estáticamente en `/storage` (`PUBLIC_BASE_URL`).
- Tests unitarios del driver local.

### Módulo de IA (`api/src/ai`)
- Proveedor intercambiable: **Anthropic** (con `AI_API_KEY`) o **mock** (sin key).
- `POST /ai/resumen-cita` genera un resumen estructurado + sugerencia comercial.

### Agente de WhatsApp (`api/src/whatsapp`)
- `GET /whatsapp/webhook` (verificación de Meta) y `POST /whatsapp/webhook` (ack).
- `POST /whatsapp/enviar-resumen` envía el resumen de una cita (IA) por WhatsApp.
- `WhatsAppService` con **modo simulación** si no hay `WHATSAPP_API_TOKEN`
  (dev/test sin coste) y modo real con la Cloud API de Meta.

### Pendiente para la siguiente fase
- Reconocimiento de mensajes entrantes del bot (RAG sobre los datos del negocio).
- Internacionalización (i18n) en frontends (requisito MVP).
- Uso de `StorageService` para logos/portadas desde el dashboard.

## Fase 3 - RAG, i18n y Media (Completada)

### Bot RAG sobre los datos del negocio (`api/src/rag`)
- `RagService.construirContexto(empresaId)` recupera empresa, servicios, profesionales,
  próximas citas y horario (`configuracion.horario`) y lo convierte en contexto textual.
- `RagService.responder(empresaId, mensaje)` usa el contexto + la IA (Anthropic o mock).
- `AIProvider.responderConsulta({ contexto, pregunta })` añadido a la interfaz e
  implementado en **mock** (respuestas deterministas por tema) y **Anthropic**
  (instrucciones para responder solo con el contexto).
- `POST /rag/responder` (autenticado) para probar el bot por HTTP.
- El webhook `POST /whatsapp/webhook` ahora **procesa mensajes entrantes**: localiza la
  empresa por su número de WhatsApp (`obtenerPorWhatsapp`), genera la respuesta con RAG
  y la envía de vuelta al cliente (modo simulación sin token).

### i18n en los frontends
- **Web (landing)**: diccionarios `es`/`en` en `lib/i18n.ts` (parte servidor en
  `lib/i18n-server.ts` por `next/headers`), selector `LanguageToggle` con cookie
  `873studio-lang`, `<html lang>` dinámico, metadata localizada y todas las cadenas
  de la landing, la página pública y el formulario de reserva traducidas.
- **Dashboard**: diccionarios `es`/`en` y `LanguageToggle` en login, registro y el
  shell del panel (navegación y cabecera). Los formularios internos se mantienen en
  español (herramienta de administración).

### Media desde el dashboard
- `SubirImagen` (dashboard): sube archivos a `POST /storage/upload` (base64), valida
  tamaño (< 2 MB), muestra previsualización y permite quitar.
- "Mi Empresa": subida de **logo** y **portada** (crear y editar) + vista con imágenes.
- La landing y la página pública `/p/:slug` muestran logo y portada de cada negocio.

### Pendiente / siguiente fase
- Reactivar la API para exponer `/whatsapp/*` y `/rag/*` (requiere reinicio del proceso).
- Configurar `AI_API_KEY` y credenciales reales de WhatsApp Cloud API para el modo real.
- Colas (BullMQ/Redis) para envíos asíncronos de WhatsApp.

## Fase 4 - Colas BullMQ para envíos asíncronos (Completada)

- Se activó `@nestjs/bullmq` (adapter correcto para `bullmq` v4; `@nestjs/bull` es para `bull`
  y fue retirado para evitar el emparejamiento incorrecto).
- `BullModule.forRootAsync` en `app.module.ts` conecta a Redis (`REDIS_HOST`/`REDIS_PORT`,
  por defecto `localhost:6379`).
- Cola `whatsapp`:
  - **Productor** `WhatsAppQueueService.encolarEnvio(destino, texto)` con reintentos
    (3, backoff exponencial).
  - **Consumidor** `WhatsAppProcessor` (`WorkerHost`) que invoca `WhatsAppService.enviarMensaje`.
  - Endpoint `POST /whatsapp/encolar` (autenticado) → devuelve `{ jobId, estado: 'encolado' }`.
- Los endpoints síncronos existentes no cambian de comportamiento.
- Tests: 22/22 (productor, procesador y controlador incluidos). Redis verificado con PONG.

### Pendiente / siguiente fase
- Reactivar la API para exponer `/whatsapp/*`, `/rag/*` y la cola BullMQ (requiere reinicio
  del proceso `dist/main.js`).
- **Operación importante**: los servidores frontend corren `next start`, que cachea el
  `BUILD_ID` al arrancar. Tras `next build`, las páginas nuevas (i18n, media) solo se sirven
  correctamente **después de reiniciar** `next start` de `:3000` y `:3002` (mientras tanto los
  chunks nuevos devuelven 400). Lo mismo aplica al API para los módulos nuevos.
- Configurar `AI_API_KEY` y credenciales reales de WhatsApp Cloud API para el modo real.

## Fase 5 - Disponibilidad, Notificaciones y Panel completo (Completada)

### Disponibilidad de citas (`api/src/citas`)
- `CitasService` reescrito con validación real:
  - `validarVentana`: respeta `configuracion.horario` del negocio por día de la semana
    (apertura/cierre) y la duración real del servicio (`servicio.duracionMinutos`).
  - `validarSolape`: rechaza reservas que solapan con otras vigentes del mismo profesional
    (o sin profesional), excluyendo las canceladas.
  - `GET /citas/disponibilidad` (público): devuelve los huecos libres de 30 min de una
    fecha para una empresa (opcional `profesionalId`/`servicioId`).
  - `actualizar(id, dto)` (PATCH autenticado): reprograma con la misma validación.
  - `cancelarPublica(id, telefono)` (POST público): valida el teléfono registrado del
    cliente antes de cancelar.
- `CitasModule` inyecta `Empresa`, `Servicio`, `Profesional` y `NotificacionesModule`.

### Notificaciones (`api/src/notificaciones`)
- `NotificacionesModule` registra la cola `whatsapp` y expone `notificarWhatsApp(destino, texto)`.
- Al crear una cita, se encola un aviso al negocio ("📅 Nueva reserva …") por la cola BullMQ.

### Gestión de catálogo (B4/B5)
- `PATCH /servicios/:id` (`activo`, nombre, duración, precio) y `PATCH /profesionales/:id`
  (`activo`, `fotoUrl`, …) con DTOs de actualización. El dashboard permite **editar** y
  **activar/desactivar** servicios y profesionales, y subir **foto** del profesional.

### Perfil y contraseña (B6)
- `PATCH /usuarios/me` (nombre, apellido, teléfono) y `PATCH /usuarios/me/password`
  (verifica `passwordActual` con bcrypt). Nueva página "Mi Perfil" en el dashboard.

### Horarios (B2)
- `HorariosEditor` en el dashboard (apertura/cierre por día o cerrado) guardado dentro de
  `configuracion.horario`. `EmpresasService.actualizar` ahora **fusiona** `configuracion`
  en lugar de reemplazarla (no pierde idioma/moneda).

### Frontend
- **Citas**: botón "Editar" por fila para reprogramar fecha/hora/servicio/profesional.
- **Resumen**: lista de próximas citas (pendientes/confirmadas) con enlace a "Ver todas".
- **Cancelación pública**: componente `CancelarCita` en `/p/:slug` (código + teléfono).
- **i18n en todo el panel**: resumen, citas, servicios, profesionales, mi empresa y perfil
  traducidos (es/en).

### Scripts y documentación (A2)
- `package.json` raíz: `dev:infra`, `dev:stop`, `dev:seed`, `dev:api`, `dev:web`, `dev:dashboard`.
- `README.md` con puesta en marcha local (infra → seed → dev), credenciales demo y notas de operación.
- Seed idempotente: asegura horario demo, crea usuario cliente y citas demo si no existen.

### Tests y calidad
- `citas.service.spec.ts`: crear (éxito + notificación, fuera de horario, solape, pasado),
  disponibilidad (huecos, ocupados, canceladas ignoradas, cerrado) y cancelación pública.
- **34/34 tests**, typecheck/lint/build limpios en los tres workspaces.

## Fase 6 - Chatbot con resumen estructurado (sin WhatsApp API)

> Corrección de rumbo solicitada por el usuario: **no se usa la API de WhatsApp (Meta)**.
> El chatbot entrega internamente el mensaje con el **resumen estructurado de la
> conversación**, tanto desde la plataforma como desde cada empresa con su propio bot.

### Backend (`api`)
- `WhatsAppService` sin la API de Meta (`graph.facebook.com`): `enviarMensaje` devuelve
  `{ enviado: true, modo: 'chatbot', texto, destino }` sin llamadas externas.
- Capa de IA: nuevo método `resumirConversacion({ empresaNombre, mensajes })` que devuelve
  un resumen estructurado + sugerencia. Implementado en **mock** (determinista por temas:
  horario, servicios/precios, citas, ubicación) y **Anthropic** (JSON estructurado).
- `RagService.conversar(empresaId, mensajes)`: responde al último mensaje del cliente con el
  contexto RAG y devuelve el resumen estructurado de toda la conversación.
- `POST /whatsapp/chat` (público):
  - Sin `slug` → **bot de la plataforma** (responde de 873studio + resumen).
  - Con `slug` → **bot de la empresa** (RAG sobre sus datos + resumen).
- Corrección de dependencias: `EmpresasModule` ahora exporta `EmpresasService` y
  `WhatsAppModule` lo importa (arregla el error de arranque de `WhatsAppController`).

### Pendiente / siguiente fase
- Configurar `AI_API_KEY` opcional (sin ella el bot opera con el proveedor mock).
- Ampliar RAG con documentos subidos por el negocio desde el dashboard.

## Fase 7 - WhatsApp como integración transversal

> WhatsApp NO es una aplicación independiente: es la capa de notificaciones del sistema.
> Flujo: **funcionalidad → evento/acción → servicio de WhatsApp → mensaje**.

### Notificaciones del ciclo de vida de citas (`api/src/citas`)
- **Nueva cita** → aviso al negocio (`notificarReserva`, ya existente).
- **Confirmación** (`PATCH /citas/:id/estado` → `CONFIRMADA`) → mensaje al cliente.
- **Cancelación** (panel o público `POST /citas/:id/cancelar`) → mensaje al cliente.
- **Reprogramación** (`PATCH /citas/:id` con cambio de fecha/servicio/profesional) → mensaje al
  cliente con la nueva fecha.
- Todos los mensajes van a la cola BullMQ (`NotificacionesService.notificarWhatsApp`).

### Recordatorios automáticos (`api/src/citas/recordatorios.service.ts`)
- `RecordatoriosService` (providers de `CitasModule`) con `setInterval` programado:
  - Cada `RECORDATORIOS_INTERVALO_MIN` (defecto 15 min) revisa citas de las próximas
    **24 horas** en estado `PENDIENTE`/`CONFIRMADA`.
  - **Primer aviso** dentro de las 24 h y **segundo aviso** ("Último recordatorio") dentro de
    las 3 h. Usa un contador `cita.recordatoriosEnviados` (nueva columna `recordatorios_enviados`
    int; con `synchronize` en dev TypeORM la crea, en producción requiere migración).
- `POST /citas/recordatorios/ejecutar` (autenticado) dispara el envío manualmente.

### Tests
- `citas.service.spec.ts` (+4): notificaciones de confirmación, cancelación (panel), 
  reprogramación y cancelación pública.
- `recordatorios.service.spec.ts`: primer aviso, segundo aviso (< 3 h), omite citas ya
  recordadas dos veces, ya con primer aviso lejos de la cita, canceladas y sin teléfono.
- **52/52 tests** (11 suites), typecheck/lint/build limpios.

### Pendiente / siguiente fase
- Configurar `AI_API_KEY` en producción.

## Fase 10 - SEO y descubrimiento de la web

> Páginas públicas con metadata dinámica por negocio, sitemap y robots para que buscadores
> y agentes de IA encuentren y citen a cada negocio.

### Web (`apps/web`)
- `generateMetadata` en `/p/[slug]`: título `${empresa.nombre} · 873studio`, descripción
  (o la del negocio), canonical y OpenGraph localizado (imagen portada/logo, locale es_EC/en_US).
- Metadata global (`app/layout.tsx`): `metadataBase` desde `NEXT_PUBLIC_SITE_URL`,
  OpenGraph y `robots` index/follow.
- `app/sitemap.ts`: landing + páginas de todos los negocios activos (dinámico).
- `app/robots.ts`: `allow /` + referencia al sitemap.
- Clave i18n `metaNegocioDesc` (es/en).

### Verificación
- typecheck/lint/build limpios en web; rutas `/sitemap.xml` y `/robots.txt` generadas.

## Fase 11 - Reseñas de clientes por negocio

> Prueba social: los clientes publican reseñas (1-5 ★) en la página pública y el negocio
> las modera desde el panel.

### Backend (`api`)
- Entidad `Resena` (`api/src/entities/resena.entity.ts`): `empresaId`, `nombreCliente`,
  `calificacion` (1-5), `comentario`, `estado` (`PUBLICADA`/`OCULTA`), `creadoEn`.
- `ResenasModule` (`api/src/resenas/`):
  - `POST /resenas` (público) crea reseña publicada.
  - `GET /resenas?empresaId=` (público) → solo publicadas.
  - `GET /resenas/admin?empresaId=`, `PATCH /resenas/:id/estado`, `DELETE /resenas/:id`
    (autenticados, validan que la reseña pertenezca a la empresa).
  - `resumen(empresaId)` → `{ promedio, total }`.
- RAG: `RagService.construirContexto` añade el bloque "Reseñas: X/5 de media (N reseñas)".

### Web (`apps/web`)
- Componente `Resenas` en `/p/[slug]`: lista publicadas (estrellas + fecha), formulario
  para dejar reseña (nombre, calificación, comentario) y agradecimiento. i18n es/en.

### Dashboard (`apps/dashboard`)
- Página `/panel/resenas`: moderación (ocultar/publicar y eliminar), badge "Oculta".
- Entrada `Reseñas` en el menú lateral y claves i18n es/en.

### Tests
- `resenas.service.spec.ts` (nuevo): crea, lista publicadas, cambia estado, rechaza de otra
  empresa, elimina, promedio/total y promedio nulo.
- `rag.service.spec.ts`: incluye el promedio de reseñas en el contexto.
- **65/65 tests** (13 suites), typecheck/lint/build limpios en api, web y dashboard.

## Fase 12 - Disponibilidad visual en la reserva pública

> El formulario de reserva (`/p/:slug`) ahora muestra los **huecos libres** reales en vez de
> un campo de hora libre, usando `GET /citas/disponibilidad` (Fase 5).

### Web (`apps/web`)
- `api.obtenerDisponibilidad({ empresaId, fecha, servicioId?, profesionalId? })`.
- `ReservaForm` consulta los huecos al cambiar fecha/servicio/profesional y muestra una
  cuadrícula de horarios seleccionables (se deselecciona la hora si deja de estar libre).
- Fecha mínima = hoy; valida que exista un horario antes de enviar.
- Claves i18n `huecosCargando`, `huecosSin`, `huecosElige`, `huecosObligatorio` (es/en).

### Verificación
- typecheck/lint/build limpios en web.

## Fase 13 - Robustez de sesión en el dashboard

> Si el JWT expira, las llamadas devuelven 401. Ahora el dashboard cierra la sesión y
> redirige al login en lugar de quedar en una pantalla rota.

### Dashboard (`apps/dashboard`)
- `lib/api.ts`: ante un `401` (fuera de `/auth/*`) borra la sesión local y redirige a `/`.

### Verificación
- typecheck/lint/build limpios en dashboard.

## Fase 14 - WhatsApp transversal: aviso de nueva reseña

> Aplica la decisión "funcionalidad → evento → WhatsApp → mensaje": cuando un cliente
> publica una reseña, el negocio recibe un aviso por WhatsApp.

### Backend (`api`)
- `ResenasService.crearPublica` ahora encola un aviso al negocio
  (`NotificacionesService.notificarWhatsApp`) con estrellas, autor y comentario, si la
  empresa tiene WhatsApp configurado.
- `ResenasModule` importa `NotificacionesModule` y `EmpresasModule`.

### Tests
- `resenas.service.spec.ts`: notifica al negocio y omite la notificación sin WhatsApp.
- **67/67 tests** (13 suites).

## Fase 15 - Promedio de reseñas en la página pública

> La página `/p/:slug` muestra la calificación promedio junto al nombre (prueba social) y
> evita un doble fetch del listado de reseñas.

### Web (`apps/web`)
- `app/p/[slug]/page.tsx`: consulta reseñas en el servidor, calcula el promedio (1 decimal)
  y lo muestra como estrellas bajo el nombre de la empresa.
- `components/Resenas.tsx`: acepta `iniciales` (SSR) y solo consulta por red si no las recibe;
  mantiene recarga tras publicar.
- Claves i18n `resenasPromedio` y `resenas` (es/en).

### Verificación
- typecheck/lint/build limpios en web.

## Fase 16 - Métricas en el Resumen del dashboard

## Fase 9 - Documentos RAG del negocio

> El bot responde ahora con el contexto RAG de **documentos que el negocio sube desde el
> dashboard** (txt, md, csv), además de servicios, profesionales, citas y horario.

### Backend (`api`)
- Nueva entidad `DocumentoEmpresa` (`api/src/entities/documento-empresa.entity.ts`):
  `empresaId`, `nombre`, `mime`, `tamanoBytes` y `texto` (contenido que alimenta el RAG).
- `DocumentosModule` (`api/src/documentos/`):
  - `DocumentosService`: `crear`, `listarPorEmpresa` y `eliminar(id, empresaId)` (valida
    propiedad: no elimina documentos de otra empresa).
  - `POST /documentos?empresaId=`, `GET /documentos?empresaId=` y `DELETE /documentos/:id`
    (autenticados).
- `RagService.construirContexto` añade el bloque "Documentos del negocio" (hasta 5
  documentos, 1500 caracteres cada uno) al contexto que usa el bot.
- `RagModule` importa `DocumentosModule`.

### Dashboard (`apps/dashboard`)
- Nueva página `/panel/documentos`: selector de archivo (lectura de texto con
  `FileReader`) o pegado manual, nombre, lista con vista previa y eliminación.
- Entrada `Documentos` en el menú lateral y claves i18n es/en.

### Nota de operación
- La API en ejecución no tiene estos endpoints hasta que se reinicie `dist/main.js`
  (regla del usuario: no se gestionan servidores en este flujo).

### Tests
- `documentos.service.spec.ts` (nuevo): crea, lista, elimina y rechaza eliminar de otra empresa.
- `rag.service.spec.ts`: incluye los documentos del negocio en el contexto.
- **57/57 tests** (12 suites), typecheck/lint/build limpios en api y dashboard.

## Fase 8 - Persistencia de conversaciones del bot

> Los resúmenes estructurados del chatbot (Fase 6) quedan disponibles para el negocio:
> cada conversación se guarda por empresa + clave de cliente, y el panel las muestra.

### Backend (`api`)
- Nueva entidad `Conversacion` (`api/src/entities/conversacion.entity.ts`): `empresaId`
  (nullable → bot de plataforma), `clienteKey`, `mensajes` (jsonb), `resumen`, `sugerencia`,
  `proveedor` y timestamps.
- `ConversacionesService` (`api/src/conversaciones/`): `registrar(...)` hace **upsert** por
  hilo (`empresaId`+`clienteKey` o solo `clienteKey` para la plataforma) y
  `listarPorEmpresa(empresaId)` devuelve los 50 más recientes.
- `POST /whatsapp/chat` ahora persiste cada conversación (incluida la respuesta del bot).
  El DTO acepta `clienteId` (hilo del cliente); si no llega, se genera uno aleatorio.
- `GET /whatsapp/conversaciones?empresaId=` (autenticado) para el panel.

### Dashboard (`apps/dashboard`)
- Nueva página `/panel/bot` con las conversaciones del bot de la empresa: resumen,
  sugerencia, últimos mensajes (burbujas cliente/bot) y proveedor.
- Entrada `Bot IA` en el menú lateral y claves i18n es/en.

### Tests
- `conversaciones.service.spec.ts` (nuevo): crea, actualiza (upsert) y lista.
- `whatsapp.controller.spec.ts`: verifica persistencia en ambos bots y el listado.
- **50/50 tests** (11 suites), typecheck/lint/build limpios en api, web y dashboard.