# CRMTOL · Fase 0: diseño del CRM agéntico para WhatsApp

Versión 0.1 · 3 de diciembre de 2026 · Estado: **borrador para aprobación** (no se ha escrito código)

Este documento cubre lo que pediste antes de programar: (1) preguntas sobre lo no definido, (2) hallazgos verificados en documentación oficial, (3) arquitectura, (4) modelo de datos multiempresa con RLS, (5) plan por fases con criterios de aceptación y (6) decisiones con costo o riesgo, con opciones y recomendación.

El repositorio `tolentinocj-afk/CRMTOL` está vacío (sin commits), así que se parte de cero.

---

## 1. Preguntas sobre lo no definido

Los cuatro adjuntos que mencionas (tarifario, flujos por servicio, horarios y tipos de cita, tono) **no llegaron**. Son necesarios desde la Fase 5; puedes enviarlos en cualquier formato (Word, Excel, PDF o texto).

### A. Negocio y piloto (Estudio Tolentino & Asociados)
1. ¿El número de WhatsApp que usarán **hoy está activo en la app WhatsApp Business** del celular? Si sí, ¿quieren seguir contestando desde la app además del CRM (Coexistence, ver §2.4) o prefieren migrar el número por completo a la API?
2. ¿Cuántos asesores atenderán la bandeja y quién tiene cada rol (propietario, administrador, asesor)?
3. ¿Cada asesor tiene su propio Google Calendar, o hay un calendario común del estudio? ¿Usan Google Workspace con dominio propio?
4. ¿La primera consulta es **gratuita o pagada**? Si es pagada, ¿se cobra antes de confirmar la cita (link de pago / Yape) o en la reunión?
5. ¿Las citas presenciales son en una sola oficina o en varias sedes? Dirección(es).
6. Volumen aproximado actual: leads por mes, mensajes por día y porcentaje que viene de anuncios de Facebook/Instagram.
7. ¿Los anuncios son **Click-to-WhatsApp** (botón "Enviar mensaje" que abre WhatsApp) o formularios de clientes potenciales (Lead Ads)? Esto cambia el costo (ver §2.2) y cómo se captura la campaña de origen.
8. Etapas del embudo que usan hoy (por ejemplo: Nuevo → Calificado → Cita agendada → Cita asistida → Propuesta enviada → Ganado / Perdido).
9. ¿Qué casos consideran "sensibles" y deben ir siempre a un humano? (por ejemplo: fiscalizaciones SUNAT en curso, procesos penales, despidos, plazos vencidos).
10. Horario de atención humana. Fuera de horario, ¿el agente responde solo en modo automático o deja borradores para el día siguiente?
11. ¿Tienen contactos o clientes en otro sistema (Excel, otro CRM) que haya que importar?

### B. Cuentas y titularidad
12. ¿El estudio tiene **Meta Business Portfolio (Business Manager) verificado**? ¿Quién lo administra?
13. ¿Bajo qué empresa (RUC) se registrará la plataforma SaaS como **Tech Provider** ante Meta, la app en Meta for Developers y la pasarela de cobro? ¿Es la misma empresa del estudio o una nueva?
14. ¿Ya tienen cuentas en Supabase, Vercel, Anthropic (Claude API), Resend y Google Cloud? Recomiendo que todas estén a nombre de la empresa SaaS, no de una persona.
15. Dominio para la plataforma y para el correo saliente (por ejemplo `app.crmtol.com` y `notificaciones@estudiotolentino.pe`).

### C. SaaS y cobro
16. Planes que imaginas (nombre, precio mensual, límites: números de WhatsApp, usuarios, conversaciones con IA, contactos). Puedo proponer una tabla si prefieres.
17. ¿El precio será en soles o en dólares? ¿Los mensajes de Meta los paga cada cliente directo a Meta con su tarjeta (modelo Tech Provider) o la plataforma los revende con margen (modelo Solution Partner)? Ver §6.1.
18. **Facturación electrónica SUNAT** de las suscripciones: ¿la emitirán desde un sistema que ya usan o hay que integrar un OSE/PSE?

### D. Cumplimiento (Ley 29733)
19. ¿El banco de datos de "clientes y prospectos" del estudio ya está **inscrito en el Registro Nacional de Protección de Datos Personales**? La plataforma usa proveedores fuera del Perú (Meta, Anthropic, Vercel, Supabase), lo que implica **flujo transfronterizo** que debe declararse.
20. ¿Tienen una política de privacidad publicada a la que pueda enlazar el primer mensaje del agente?
21. Plazo de conservación de conversaciones y datos de leads no convertidos.

---

## 2. Hallazgos verificados (al 3 de diciembre de 2026)

Marco con **[Oficial]** lo leído en documentación de Meta, Anthropic o el proveedor, y con **[Tercero]** lo que solo pude confirmar en fuentes secundarias. Todo lo marcado [Tercero] se volverá a verificar antes de la fase que lo usa.

### 2.1 Versión de la API
- **Graph API v26.0** es la versión más reciente que encontré, lanzada el 29 de julio de 2026. v20.0 se retiró el 24 de septiembre de 2026 y **v21.0 se retira el 21 de enero de 2027**. [Oficial] [Blog de Meta](https://developers.facebook.com/blog/post/2026/07/29/introducing-graph-api-v26-and-marketing-api-v26/)
- Decisión: la versión será una variable de configuración (`META_GRAPH_VERSION=v26.0`) con prueba de humo al cambiarla.
- Cambio de modelo de cuentas (desde el 23 de septiembre de 2026): la WABA se divide en **WhatsApp account (WAAC)** y **Messaging account**; los IDs actuales siguen funcionando. `paid_messaging_account_id` pasa a `messaging_account_id` (migración antes del 31 de diciembre de 2026). [Oficial] [Changelog de WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/changelog)
- **Usernames y BSUID** (2026): un usuario puede escribir con nombre de usuario y sin número visible; en ese caso los webhooks omiten `wa_id`/`from`. El modelo de contacto debe aceptar BSUID además del teléfono. [Oficial] [Changelog](https://developers.facebook.com/documentation/business-messaging/whatsapp/changelog)

### 2.2 Precios por mensaje y ventana de 24 horas
- **Precio por mensaje** (desde el 1 de julio de 2025): se cobra solo lo que envía el negocio y solo si se entrega. Categorías de plantilla: Marketing, Utility, Authentication. Sin plantilla: **Service** (incluye respuestas humanas y de IA de terceros) y Meta Business Agent. [Oficial] [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- **Cambio importante desde el 1 de octubre de 2026**: los mensajes de servicio (respuestas libres dentro de la ventana) **ya no son gratis**. Los primeros **1.000 por número al mes** siguen gratis; luego se cobran a la tarifa de utility del país. Las plantillas utility dentro de la ventana también se cobran. Sin método de pago registrado, los mensajes de servicio dejan de entregarse. [Oficial] [Non-template messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages)
- **Ventana de atención de 24 horas**: se abre o reinicia con cada mensaje o llamada del usuario. Dentro de ella se puede enviar texto libre; fuera, solo plantillas aprobadas. [Oficial] [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- **Ventana gratuita por anuncios (Free Entry Point)**: si el usuario escribe desde un anuncio **Click-to-WhatsApp** en la app móvil y el negocio responde, se abre una ventana de **hasta 7 días** (antes 72 h) en la que marketing, utility, authentication y service son **gratis**. Muy relevante para el estudio, cuyos leads vienen de anuncios. [Oficial] [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- **Tarifas para Perú (+51)**, vigentes desde el 1 de octubre de 2026, en USD por mensaje: Marketing **0,0703**; Utility **0,0300**; Authentication **0,0300**; Service (después de los 1.000 gratis) **0,0300**. Utility y authentication subieron desde 0,0200. Perú es un mercado propio en el tarifario (no está agrupado). [Tercero, coinciden dos fuentes: [Voltade](https://voltade.com/learn/whatsapp/whatsapp-api-pricing-changes-october-2026), [FormBeep](https://formbeep.com/whatsapp-api-pricing/)] La página oficial confirma que en Perú subieron utility y authentication el 1 de octubre, pero no pude extraer el CSV del tarifario; lo verificaré antes de la Fase 2.
- **Facturación en soles (PEN)** disponible desde el 1 de abril de 2026; la moneda se elige al crear la cuenta y no se puede cambiar después. [Oficial] [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- Actualizaciones de tarifas: solo trimestrales (1 de enero, abril, julio y octubre). El tarifario se guardará en una tabla versionada.

### 2.3 Embedded Signup (alta del número por cada cliente)
- Versión por defecto **v4**; v2 y v3 se deprecaron el 15 de octubre de 2026. **v5** disponible desde el 20 de octubre de 2026, con Coexistence activado por defecto. [Oficial] [Changelog](https://developers.facebook.com/documentation/business-messaging/whatsapp/changelog)
- Flujo: inicio de sesión de Facebook, selección o creación del portafolio y la cuenta, número de teléfono y verificación por SMS o voz, permisos, éxito. Devuelve `waba_id`, `phone_number_id` y un **código** que el servidor intercambia por un token del negocio. [Oficial] [Embedded Signup](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview), [Flujo por defecto](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/default-flow/)
- Pasos posteriores del servidor: intercambiar el código, **registrar el número** en Cloud API (no aplica en Coexistence), **suscribir la app a los webhooks** de la cuenta del cliente y, como Tech Provider, pedir al cliente que añada su método de pago.
- Requisitos para ser Tech Provider: app con **App Review** y acceso avanzado a `whatsapp_business_management` y `whatsapp_business_messaging`. Límite por defecto de **10 clientes nuevos cada 7 días**; sube a **200** tras verificación del negocio, App Review y Access Verification. [Oficial] [Embedded Signup](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/overview)
- Implicación: App Review toma semanas. El piloto del estudio puede arrancar con su número conectado directamente en la app propia (sin Embedded Signup), mientras corre la revisión.

### 2.4 Coexistence (usar la app WhatsApp Business y la API con el mismo número)
- Permite conectar un número que ya usa la app WhatsApp Business: se sigue respondiendo desde el celular y el CRM recibe todo. Requiere app 2.24.17 o superior. [Oficial] [Onboarding de usuarios de la app](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
- Sincroniza contactos e **historial de los últimos 6 meses** (sin grupos); hay **24 horas** tras el alta para pedir la sincronización. Los mensajes enviados desde la app llegan por el webhook `smb_message_echoes` y **son gratis**; no abren ventana de 24 h en la API.
- Limitaciones: rendimiento fijo de **20 mensajes por segundo**; se desactivan mensajes temporales, ver una vez, ubicación en tiempo real y listas de difusión; se desvinculan los dispositivos acompañantes (se pueden volver a vincular hasta 4, salvo WhatsApp para Windows). Si el celular principal está inactivo unos 14 días, la conexión puede caer.
- **Perú**: la lista oficial de países que leí (changelog de octubre de 2025 y abril de 2026) no menciona a Perú; una fuente de terceros dice que ya está disponible "globalmente" ([Chakra](https://chakrahq.com/article/whatsapp-coexistence-live-eu-uk-europe-whatsapp-business-for-api-live)). **No verificado**: lo comprobaré con el número real en la Fase 2.

### 2.5 Políticas sobre IA
- Las **WhatsApp Business Solution Terms** (modificadas el 6 de marzo de 2026, según fuente que cita el texto) prohíben a los "AI Providers" usar la plataforma cuando la IA de propósito general es la funcionalidad **principal** que se ofrece; Meta decide a su discreción. Aplica desde el 15 de enero de 2026 a proveedores existentes. Un agente que atiende **solo los servicios del propio negocio** (ventas, citas, soporte) es uso **incidental**, que es exactamente nuestro caso. [Tercero que cita el texto oficial: [LearnMind](https://www.learnmind.ai/blog-post/whatsapp-business-ai-chatbot-2026-policy-guide)] Página oficial: [Business Solution Terms](https://www.whatsapp.com/legal/business-solution-terms).
- La misma cláusula prohíbe que el proveedor de IA use los datos de WhatsApp para **entrenar modelos**. La API comercial de Anthropic no entrena con datos de clientes por defecto; lo dejaré documentado en el DPA.
- Meta tiene una **política de precios para AI Providers** (los cambios del 1 de octubre no les aplican; tienen su propio esquema). No pude leer la página oficial ([AI providers](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/ai-providers)) porque falló la descarga. Riesgo a confirmar: que la plataforma SaaS no sea clasificada como "AI Provider". Mitigación de diseño: el agente se limita al catálogo del cliente, no responde temas generales y siempre hay derivación a humano.
- Alternativa de Meta: **Meta Business Agent**, cobrado a USD 2 por millón de tokens (unos 4 a 5 centavos por mensaje). No lo recomiendo como motor principal (ver §6.5).

### 2.6 API de Claude (modelos y precios)
Fuente [Oficial]: [Precios](https://platform.claude.com/docs/en/about-claude/pricing), [Modelos](https://platform.claude.com/docs/en/models/overview). USD por millón de tokens.

| Modelo (ID) | Entrada / Salida | Lectura de caché | Uso sugerido |
|---|---|---|---|
| Haiku 5.5 (`claude-haiku-5-5`) | 0,10 / 0,50 (prompts ≤100K) | 0,01 | Clasificar intención, resumir, extraer datos |
| Sonnet 5.5 (`claude-sonnet-5-5`) | 2 / 10 | 0,10 | **Agente conversacional por defecto** |
| Opus 5.5 (`claude-opus-5-5`) | 4 / 20 | 0,20 | Casos complejos, propuestas, evaluaciones |
| Fable 5.2 (`claude-fable-5-2`) | 8 / 40 | 0,20 | No necesario para este caso |

- Todos con 1M de contexto. Batch con 50% de descuento (útil para resúmenes nocturnos y puntaje de leads).
- **Estimación** por turno del agente con Sonnet 5.5 (unos 6.000 tokens de entrada, 5.000 en caché, y 300 de salida): cerca de **USD 0,006**. Una conversación de 20 turnos cuesta unos **USD 0,10 a 0,15**, menos que un mensaje de marketing de WhatsApp. Con Haiku 5.5 sería unas 10 a 20 veces menor. Son cálculos míos, no cifras publicadas.
- El modelo será configurable por empresa y por tarea, y cada ejecución registra tokens y costo.

### 2.7 Pasarelas de cobro recurrente en Perú
No encontré documentación oficial accesible de todas; esto es lo que hay:

| Pasarela | Cobro recurrente | Comisión aprox. (tarjeta peruana) | Notas |
|---|---|---|---|
| **Culqi** (grupo BCP) | **Sí, API de Planes y Suscripciones** (tarjeta guardada + plan) [Tercero: [especificación OpenAPI](https://apis.io/apis/culqi/culqi-subscriptions-api/), [manual](https://culqi.com/static/files/manuals/manual-suscripciones.pdf)] | 3,44% + USD 0,20 [Tercero] | PEN o USD, abono en 2 días hábiles, acepta Yape para pagos únicos |
| Mercado Pago | Suscripciones (preapproval) en otros países; **disponibilidad en Perú no verificada** | 3,49% + S/ 1,00 + IGV [Tercero] | Buena API, UX de suscripción menos limpia |
| Izipay / Niubiz | Limitado (tokens de recurrencia, integración más pesada) | 3,44–3,45% + S/ 0,60–0,69 + IGV [Tercero] | Niubiz requiere certificación |
| Stripe | Excelente, pero **no acepta empresas peruanas** directamente (requiere entidad en EE. UU.) [Tercero, fuentes en conflicto] | – | Solo si se crea una empresa fuera |

Fuentes de comisiones: [Cusco Creativos](https://cuscocreativos.com/pasarelas-de-pago-peru/), [Devsprinters](https://devsprinters.site/blog/comparativa-pasarelas-pago-peru-2026), [Alaz](https://alaz.pe/blog/pasarela-de-pago-peru-como-elegir-culqi-stripe-izipay-niubiz). Recomendación en §6.6.

---

## 3. Arquitectura

### 3.1 Vista general

```
                 Meta (WhatsApp Cloud API v26.0)          Google Calendar   Resend   Culqi
                    │ webhooks        ▲ envíos                 ▲               ▲        │ webhooks
                    ▼                 │                        │               │        ▼
┌──────────────────────────── Vercel (Next.js App Router, TypeScript) ─────────────────────────┐
│  /api/webhooks/whatsapp  → verifica firma → guarda evento (idempotente) → encola → 200 OK   │
│  /api/webhooks/culqi, /api/webhooks/resend                                                    │
│  UI: bandeja, CRM kanban, citas, flujos, panel, administración (Server Components + Actions) │
└───────────────┬───────────────────────────────────────────────┬──────────────────────────────┘
                │                                               │ eventos
                ▼                                               ▼
┌──────────────────── Supabase ───────────────────┐   ┌──────── Cola de trabajos (Inngest) ────────┐
│ Postgres + RLS por empresa                      │◀──│ procesar-mensaje → agente Claude (tools)   │
│ Auth (usuarios internos)                        │   │ enviar-mensaje (respeta ventana y límites) │
│ Realtime (bandeja en vivo)                      │   │ recordatorios y secuencias (sleepUntil)    │
│ Storage (multimedia, cifrado en reposo)         │   │ sincronizar plantillas y calendario        │
│ Vault (tokens de Meta, Google, Culqi cifrados)  │   │ reintentos con backoff y cola de errores   │
│ pgvector (base de conocimiento)                 │   └────────────────────────────────────────────┘
└─────────────────────────────────────────────────┘                    │
                                                                       ▼
                                                           API de Claude (modelo configurable)
```

### 3.2 Decisiones técnicas
- **Stack base sin cambios**: Next.js (App Router) + TypeScript, Supabase, Vercel, Claude API, Google Calendar, Resend. Proyecto de Supabase en la región **São Paulo (sa-east-1)**, la más cercana a Lima.
- **Cola**: recomiendo **Inngest** (alternativas en §6.3). Ofrece funciones durables con reintentos, esperas programadas (recordatorios, secuencias), concurrencia por empresa y límites de frecuencia, que es lo que necesitan los módulos 5, 6 y 7.
- **Monorepo simple**: `apps/web` (Next.js), `packages/core` (dominio y reglas), `packages/whatsapp` (cliente Cloud API), `packages/agent` (agente y herramientas), `supabase/` (migraciones, semillas, pruebas de RLS con pgTAP).
- **Pruebas**: Vitest (unidad), pgTAP (RLS y aislamiento), Playwright (flujos de interfaz), pruebas de contrato de webhooks con cargas reales de Meta firmadas.

### 3.3 Flujo de un mensaje entrante
1. Meta envía `POST` al webhook. Se valida **`X-Hub-Signature-256`** (HMAC-SHA256 con el App Secret sobre el cuerpo crudo). Si falla, se responde 401 y se registra.
2. Se guarda el evento crudo en `webhook_events` con clave única (`wamid` o `id+status+timestamp`). Si ya existía, se responde 200 sin reprocesar (**idempotencia**).
3. Se responde 200 en menos de 1 segundo y se emite un evento a la cola.
4. El trabajador resuelve la empresa por `phone_number_id`, crea o actualiza contacto y conversación, guarda la referencia del anuncio (`referral`: ad_id, source_url, ctwa_clid) si viene de Click-to-WhatsApp, descarga la multimedia a Storage y actualiza `last_inbound_at` (ventana de 24 h).
5. Si el agente está activo para esa conversación, se ejecuta (§3.5); si un humano tomó el chat, solo se notifica a la bandeja en tiempo real.

### 3.4 Control de la ventana y envío
- Una sola función `puedeEnviar(conversación, tipo)` decide: texto libre si `ahora < last_inbound_at + 24 h`; si no, solo plantilla aprobada. También considera la ventana gratuita de anuncios (hasta 7 días) para estimar costos.
- Todo envío pasa por la cola, que aplica: opt-out del contacto, límites de frecuencia por contacto y empresa, cupo del plan y horario permitido.
- Cada mensaje guarda su categoría y su costo estimado según el tarifario vigente; el costo real se concilia con la API de analítica de Meta.

### 3.5 Agente de IA
- **Motor**: Claude con uso de herramientas. Prompt de sistema con identidad del negocio, tono, límites y servicios vigentes, en caché para reducir costo.
- **Herramientas** (cada llamada queda auditada):
  `buscar_conocimiento`, `obtener_servicio_y_precio`, `actualizar_calificacion` (necesidad, urgencia, tipo de cliente, presupuesto), `mover_etapa`, `consultar_disponibilidad`, `agendar_cita`, `reprogramar_cita`, `cancelar_cita`, `crear_tarea`, `registrar_consentimiento`, `registrar_baja`, `derivar_a_humano`.
- **Barreras**:
  - Los precios **solo** salen de `obtener_servicio_y_precio`; un validador revisa cada borrador y bloquea cualquier monto que no coincida con la base.
  - Clasificador previo (Haiku) que detecta reclamo, caso sensible, pedido de humano o tema ajeno, y deriva sin pasar por el agente.
  - Instrucción y verificación de no dar asesoría definitiva ni prometer resultados; frase de aviso de que es un asistente virtual.
- **Modos**: `borrador` (por defecto: el asesor aprueba, edita o descarta desde la bandeja), `automático por tipo` (por ejemplo: saludo, información de servicios y agendamiento automáticos; objeciones con borrador) y `pausado` (botón "tomar el chat").
- **Evaluación**: conjunto de conversaciones de prueba (incluidas trampas: pedir precio inexistente, pedir opinión legal definitiva, reclamo) que se ejecuta en cada cambio del prompt.

### 3.6 Seguridad
- RLS en todas las tablas con `tenant_id`. La llave de servicio solo se usa en los trabajadores, que siempre filtran por la empresa resuelta del evento.
- Tokens de Meta, Google y pasarela cifrados en **Supabase Vault**; nunca se envían al navegador.
- Secretos en variables de entorno de Vercel e Inngest; `.env.example` documentado.
- Registro de auditoría de solo inserción (sin `UPDATE` ni `DELETE`, ni siquiera para administradores).
- Límites de uso por empresa (mensajes, tokens de IA, usuarios) aplicados en la cola.

---

## 4. Modelo de datos (multiempresa con RLS)

Todas las tablas de negocio llevan `tenant_id uuid not null` y una política RLS. Convención: `id uuid`, `created_at`, `updated_at`, y `deleted_at` donde aplique la eliminación lógica.

### 4.1 Empresas, usuarios y planes
| Tabla | Campos clave |
|---|---|
| `tenants` | nombre, RUC, zona horaria, moneda, plan_id, estado |
| `memberships` | tenant_id, user_id (Supabase Auth), rol (`owner`, `admin`, `agent`), activo |
| `plans` | nombre, precio, límites (jsonb: usuarios, números, conversaciones IA, contactos) |
| `subscriptions` | tenant_id, plan_id, pasarela, id externo, estado, periodo actual |
| `usage_counters` | tenant_id, periodo, métrica, valor |
| `audit_log` | tenant_id, actor (usuario, agente, sistema), acción, entidad, antes/después (jsonb), ip, fecha |

### 4.2 WhatsApp
| Tabla | Campos clave |
|---|---|
| `wa_accounts` | messaging_account_id (waba_id), waac_id, token cifrado (ref. Vault), moneda, estado |
| `wa_phone_numbers` | wa_account_id, phone_number_id (único global), número visible, nombre, calidad, coexistence (bool), límite de mensajes |
| `wa_templates` | nombre, idioma, categoría, estado de aprobación, componentes (jsonb), variables |
| `webhook_events` | proveedor, clave de idempotencia (única), carga cruda, firma válida, estado de proceso, error |
| `wa_rate_card` | país, categoría, tarifa USD, vigente desde/hasta |

### 4.3 Contactos y conversaciones
| Tabla | Campos clave |
|---|---|
| `contacts` | teléfono E.164, wa_id, bsuid, nombre, email, tipo (persona natural o empresa), documento, campos personalizados (jsonb), puntaje, asesor dueño |
| `contact_sources` | contact_id, canal, ad_id, campaña, conjunto, ctwa_clid, url de origen, fecha |
| `custom_field_defs`, `tags`, `contact_tags` | definiciones por empresa |
| `consents` | contact_id, finalidad, canal, otorgado (bool), fecha, origen, evidencia (mensaje o formulario), revocado_en |
| `conversations` | contact_id, phone_number_id, estado, asignado_a, modo del agente (`draft`, `auto`, `paused`), last_inbound_at, ventana gratuita hasta |
| `messages` | conversation_id, dirección, autor (`contact`, `user`, `agent`, `system`, `app_echo`), tipo, cuerpo, media_path, wamid (único), plantilla, categoría, costo estimado, estado (`draft`, `queued`, `sent`, `delivered`, `read`, `failed`), aprobado_por |
| `message_status_events` | message_id, estado, fecha, error |
| `internal_notes`, `quick_replies` | notas por conversación y respuestas rápidas por empresa |

### 4.4 CRM
| Tabla | Campos clave |
|---|---|
| `pipelines`, `pipeline_stages` | etapas configurables con orden, probabilidad y tipo (abierta, ganada, perdida) |
| `opportunities` | contact_id, pipeline/etapa, servicio, valor estimado, moneda, motivo de pérdida, cerrada_en |
| `lead_qualifications` | opportunity_id, necesidad, urgencia, tipo de cliente, presupuesto, fuente (agente o humano) |
| `tasks` | asignado_a, vence_en, estado, entidad relacionada |
| `activities` | línea de tiempo unificada del contacto (mensaje, cita, correo, cambio de etapa, nota) |

### 4.5 Base de conocimiento y agente
| Tabla | Campos clave |
|---|---|
| `kb_services` | nombre, área (tributario, laboral, contable, legal), descripción, precio, tipo de precio (fijo, desde, a cotizar), moneda, activo |
| `kb_faqs`, `kb_documents`, `kb_chunks` | contenido y embedding (pgvector) |
| `agent_configs` | modelo, tono, modo por tipo de mensaje, reglas de derivación, versión del prompt |
| `agent_runs` | conversation_id, modelo, tokens entrada/salida/caché, costo, latencia, resultado |
| `agent_tool_calls` | run_id, herramienta, argumentos, resultado, error |
| `handoffs` | conversation_id, motivo, creado_por, resuelto_por |

### 4.6 Citas
| Tabla | Campos clave |
|---|---|
| `calendar_connections` | user_id, cuenta Google, token cifrado, calendar_id |
| `appointment_types` | nombre, modalidad (virtual o presencial), duración, precio, buffer, anticipación mínima |
| `availability_rules` | asesor, día, rango horario, excepciones |
| `appointments` | contacto, asesor, tipo, inicio/fin, estado (`pending`, `confirmed`, `rescheduled`, `cancelled`, `attended`, `no_show`), gcal_event_id, enlace de reunión |

### 4.7 Seguimientos, flujos, correo y cobro
| Tabla | Campos clave |
|---|---|
| `sequences`, `sequence_steps`, `sequence_enrollments` | disparador por etapa, espera, plantilla, condición de salida |
| `frequency_policies` | máximo de mensajes por contacto por día/semana |
| `flows`, `flow_versions`, `flow_runs` | grafo (jsonb) versionado, ejecuciones por contacto |
| `email_domains`, `email_messages` | dominio verificado en Resend, estado SPF/DKIM/DMARC, mensajes y eventos |
| `invoices`, `payments` | cobros de suscripción y conciliación con la pasarela |
| `data_subject_requests` | acceso, rectificación, cancelación u oposición (ARCO), estado y archivo exportado |

### 4.8 Patrón de RLS
```sql
-- Función estable que lee las empresas del usuario autenticado
create function app.is_member(t uuid, min_role text default 'agent') returns boolean ...;

alter table contacts enable row level security;
create policy tenant_read  on contacts for select using (app.is_member(tenant_id));
create policy tenant_write on contacts for insert with check (app.is_member(tenant_id));
-- Las tablas de configuración exigen app.is_member(tenant_id, 'admin')
```
Pruebas obligatorias (pgTAP) en CI: un usuario de la empresa A no puede leer, insertar, actualizar ni borrar filas de la empresa B en **ninguna** tabla. La prueba recorre automáticamente todas las tablas con `tenant_id`, para que una tabla nueva sin política haga fallar el CI.

---

## 5. Plan por fases y criterios de aceptación

Cada fase se despliega en Vercel (preview y producción), incluye pruebas y cierra con un informe: qué se hizo, cómo probarlo y qué falta.

| Fase | Contenido | Criterios de aceptación |
|---|---|---|
| **0. Diseño** | Este documento | Aprobado por ti, con las preguntas de §1 respondidas o marcadas como supuestos |
| **1. Fundaciones** | Repo, CI, Next.js, Supabase, login, empresas, roles, auditoría, `.env.example`, semillas | Dos empresas de prueba aisladas; pgTAP verifica RLS en todas las tablas; acciones de usuarios en `audit_log`; despliegue en Vercel |
| **2. WhatsApp núcleo** | Conexión del número del estudio, webhooks con firma e idempotencia, envío y recepción de texto y multimedia, estados, ventana de 24 h, sincronización de plantillas, tarifario | Un webhook con firma inválida se rechaza; el mismo evento enviado 3 veces genera 1 mensaje; un envío libre fuera de 24 h se bloquea y sugiere plantilla; estados enviado/entregado/leído visibles; multimedia descargada a Storage |
| **3. Bandeja compartida** | Conversaciones en tiempo real, asignación, notas internas, respuestas rápidas, tomar el chat | Dos asesores ven el mismo mensaje en menos de 2 s; las notas nunca se envían al contacto; "tomar el chat" pausa al agente y queda auditado |
| **4. CRM** | Contactos, campos personalizados, etiquetas, kanban, origen del anuncio, tareas, historial, valor | Un lead de Click-to-WhatsApp aparece con anuncio y campaña; mover tarjetas registra actividad; filtros por etiqueta, origen y etapa |
| **5. Agente IA (borrador)** | Base de conocimiento editable, calificación, objeciones, derivación, herramientas, evaluación | En el set de pruebas: 0 precios inventados, 100% de derivación en reclamos y casos sensibles, ninguna asesoría definitiva; borradores aprobables desde la bandeja; costo por conversación visible |
| **6. Citas** | Google Calendar, tipos de cita, confirmación, recordatorios, reprogramación, cancelación, inasistencias | Solo se ofrecen horarios realmente libres; una cita crea el evento con enlace; recordatorios a 24 h y 2 h; inasistencia registrable. **Hito: piloto en producción del estudio** |
| **7. Seguimientos** | Secuencias por etapa, plantillas fuera de 24 h, límites de frecuencia, baja inmediata | Escribir "BAJA" (u otras variantes) detiene todo envío en menos de 1 minuto y registra la revocación; nunca se supera el límite configurado |
| **8. Correo** | Resend con dominio autenticado, confirmaciones, propuestas, historial | SPF, DKIM y DMARC validados en el panel; cada correo aparece en la línea de tiempo con su estado |
| **9. Panel de control** | Métricas por origen, respuesta, conversión, citas, cierres, costos de mensajes e IA, desempeño | Cifras cuadran con consultas de control sobre los datos de prueba; filtros por fecha, asesor y campaña |
| **10. SaaS y cumplimiento** | Embedded Signup, planes, límites, cobro recurrente, autoalta de empresas, exportación y eliminación por contacto | Una empresa nueva se registra, conecta su número y paga sin intervención; al superar el límite se bloquea con aviso; exportación ARCO en JSON/PDF y eliminación con traza |
| **11. Constructor de flujos** | Editor visual de disparadores, condiciones y acciones, combinable con el agente | Un flujo creado sin código (por ejemplo: "si viene de la campaña X, enviar menú y asignar a laboral") se ejecuta y queda versionado |

Notas de orden:
- El consentimiento y la baja (Ley 29733) se implementan de forma mínima desde la Fase 2, no solo en la 7.
- El **trámite de Tech Provider y App Review** se inicia en paralelo durante la Fase 1, porque tarda semanas y bloquea la Fase 10.
- El constructor visual va al final porque es el módulo más grande y depende de todos los demás; si lo quieres antes, puedo adelantar una versión de reglas sin editor visual.

---

## 6. Decisiones con costo o riesgo (opciones y recomendación)

### 6.1 Modelo ante Meta
- **A. Tech Provider (recomendado)**: cada cliente paga sus mensajes directo a Meta con su tarjeta; la plataforma no asume deuda ni riesgo de cobranza. Requiere App Review.
- B. Solution Partner: la plataforma revende mensajes con su línea de crédito y puede poner margen, pero exige acreditación, línea de crédito y asume el riesgo de impago.
- C. Usar un BSP (360dialog, Twilio, Gupshup): arranque más rápido, pero añade un costo mensual o un recargo por mensaje y otra dependencia.

### 6.2 Número del estudio
- **A. Coexistence (recomendado si Perú está habilitado)**: conserva el historial y permite contestar desde el celular. Límite de 20 mensajes por segundo, más que suficiente.
- B. Migrar el número completo a la API: sin la app en el celular; más control.
- C. Número nuevo: sin riesgo, pero pierde la continuidad con los clientes actuales.

### 6.3 Cola de trabajos
- **A. Inngest (recomendado)**: funciones durables, esperas programadas, concurrencia por empresa, buen soporte en Vercel. Tiene plan gratuito y luego costo por ejecución.
- B. Trigger.dev: similar, con ejecución más larga por tarea.
- C. Supabase Queues (pgmq) + cron: sin proveedor adicional, pero hay que construir reintentos, programación y observabilidad a mano.

### 6.4 Modelo de IA
- **Recomendado**: Sonnet 5.5 para el agente, Haiku 5.5 para clasificar y resumir, Opus 5.5 opcional para propuestas. Configurable por empresa.

### 6.5 Motor del agente
- **A. Claude con herramientas propias (recomendado)**: control total de las barreras, el registro en el CRM y el costo; independiente del canal.
- B. Meta Business Agent: menos integración, pero unos 4 a 5 centavos por mensaje, menos control y sin acceso directo a nuestras herramientas.

### 6.6 Pasarela de cobro
- **A. Culqi (recomendado)**: API de suscripciones con tarjeta guardada, soles o dólares, empresa peruana. Se integra detrás de una interfaz `PaymentProvider` para poder cambiar.
- B. Mercado Pago: alternativa si se confirma la disponibilidad de suscripciones en Perú.
- C. Stripe: solo con una empresa en el extranjero.
- Complemento: emisión de comprobantes electrónicos SUNAT mediante un OSE/PSE (pregunta 18).

### 6.7 Riesgos principales
| Riesgo | Impacto | Mitigación |
|---|---|---|
| Meta interpreta la plataforma como "AI Provider" | Alto | Agente limitado al catálogo de cada negocio; leer la política oficial antes de la Fase 5 |
| App Review se demora o es rechazado | Medio | Iniciar en Fase 1; piloto del estudio con conexión directa |
| Coexistence no disponible en Perú | Bajo | Opción B o C de §6.2 |
| Costos de mensajes de servicio desde octubre de 2026 | Medio | Medición por conversación, anuncios Click-to-WhatsApp (ventana gratuita de 7 días), alertas de presupuesto |
| Transferencia internacional de datos (Ley 29733) | Medio | Declarar el flujo transfronterizo, cláusulas en la política de privacidad, DPA con proveedores |
| Respuesta incorrecta del agente | Alto | Modo borrador por defecto, validador de precios, set de evaluación en CI |

---

## 7. Lo que necesito de ti para empezar la Fase 1
1. Aprobación de este diseño (o cambios).
2. Respuestas a las preguntas de §1, sobre todo 1, 12, 13, 14 y 17.
3. Los cuatro adjuntos pendientes (tarifario, flujos por servicio, horarios y tipos de cita, tono).
