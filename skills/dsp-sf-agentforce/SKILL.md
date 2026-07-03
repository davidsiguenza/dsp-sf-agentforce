---
name: dsp-sf-agentforce
description: >-
  Orchestrates the full Agentforce agent creation cycle — from requirements to production deploy — without needing to know which individual ADLC skills to invoke or in which order. Covers Employee Agents, Service Agents (B2C Commerce + SFN, and generic), and custom agents. Applies known gotchas from field experience automatically. Use whenever building a new Salesforce Agentforce agent or iterating significantly on an existing one.
---

# Crear un Agente Agentforce — Workflow DSP

## Cuándo invocar esta skill

- Crear un agente desde cero (cualquier tipo)
- Retomar un agente existente tras pausa larga
- Añadir topics o actions a un agente existente
- Diagnosticar por qué un agente no funciona como se espera

---

## Paso 0 — Contexto previo (siempre)

Recopilar antes de empezar:

| Pregunta | Para qué |
|---|---|
| ¿Tipo de agente? | Employee / Service B2C / Service genérico / Custom |
| ¿Alias de org? | `sf org list` para ver disponibles |
| ¿Qué hace el agente? | Definir scope, objetos, acciones |
| ¿Hay agente previo de referencia? | Ver proyectos activos más abajo |

---

## Workflow por fases

### Fase 1 — Arquitectura

```
/agentforce-adlc:agentforce-architecture-analyze
```

Input: descripción del caso de uso, objetos que necesita, acciones deseadas.
Output: qué Apex Invocable Actions/Flows hacer, qué topics definir, qué named credentials configurar.

### Fase 2 — Generar el .agent file

```
/agentforce-adlc:agentforce-generate
```

Recursos de referencia para la generación:
- Sintaxis y patterns → `packages/agentscript/SF-Agent-Script/`
- Base B2C Commerce → `packages/agentscript/AgentforceB2CCommerce/agentscript.md`

### Fase 3 — Implementar las Actions

Para Apex Invocable Actions generar con `/platform-apex-generate`, luego:

```bash
sf deploy metadata --source-dir force-app --target-org <alias>
```

Para Flows: crear en Setup UI o con `/automation-flow-generate`.

### Fase 4 — Deploy del bundle

```bash
# Verificar apiVersion en sfdx-project.json ANTES de ejecutar
sf deploy metadata --source-dir force-app --target-org <alias>
```

- `AiAuthoringBundle` requiere `apiVersion: 67.0`
- `GenAiPlannerBundle` funciona con `apiVersion: 66.0`

Si aparece error "can't change the field Target" → ver sección Gotchas.

### Fase 5 — Testing iterativo

```
/agentforce-adlc:agentforce-test
```

Para trazar qué ocurre en tiempo real:
```
/platform-tracing-agentforce-configure   ← configurar trazas primero
/agentforce-adlc:agentforce-observe
```

### Fase 6 — Deploy a producción / SFN (solo Service Agents en storefront)

```
/dsp-sf-agent-deployment:dsp-sf-agent-deployment
```

Cubre: Messaging Session, MIAW channel, ESD, SFN `<ShopperAgent>`, variable de entorno `commerceAgent`, CSP, header launcher, domain gotcha.

---

## Gotchas críticos (experiencia de campo)

### Employee Agent — callerSlackId
`UserInfo.getUserId()` devuelve el Einstein User (`noreply@...`), **NO** el empleado que está hablando.

**Fix:** Todas las actions aceptan `callerSlackId` como input explícito. Resuelven el member por `LoyaltyProgramMember.SlackUserId__c` o campo propio.
En Agent Builder test → Set Context → `callerSlackId = <Slack User ID real>`.

### isConfirmationRequired — triple loop
`isConfirmationRequired: true` en el bundle + `require_user_confirmation: True` en .agent + instrucciones LLM de confirmación = el agente confirma, ejecuta, pero el LLM no reporta success. La acción corre pero parece rota.

**Fix:** `isConfirmationRequired: false` en el bundle. Dejar confirmación solo en instrucciones del topic.

### Re-publicar — Target field error
"Can't change the field Target" al republicar **NO** significa que publicó mal.

**Fix:** Verificar BotVersion (casi siempre ya existe Inactive). Solo `activate` esa versión. Quitar `<target>` del bundle-meta tras la primera activación.

### API version obligatorio
- Verificar `apiVersion` en `sfdx-project.json` SIEMPRE antes del deploy
- Mismatch entre API del bundle y del proyecto → errores crípticos

### Keyword en AgentScript
- ✅ Correcto: `topic`
- ❌ Incorrecto: `subagent`
- Referencias en instrucciones: `{!@actions.alias}` (no `{actions.alias}`)
- `filter_from_agent: True` **suprime** el componente del renderer → NUNCA en componentes que quieras renderizar

### ESD / Carousel — renderer no resuelve
Si el widget muestra placeholder pero no la LWC: el ESD sirve snapshot publicado ANTES del deploy del renderer.

**Fix:** Republicar el ESD en Setup (aunque sea sin cambios funcionales). Comparar `EmbeddedServiceConfig.LastModifiedDate` vs fecha de deploy antes de diagnosticar.

---

## Configuración por tipo de agente

### Employee Agent (referencia: SEChampions)

- Usar session variable o input `callerSlackId` en todas las actions
- Probar en Agent Builder: Set Context → `callerSlackId = <ID real>`
- Slack workflow: Flow que crea una Transaction Journal → Process acredita puntos
- Org de referencia: `SEChampionsAgent`, dir: `projects/SEChampions/`

### Service Agent B2C Commerce (referencia: sfn-agentforce-b2c-pack)

- **No partir de cero.** Usar `projects/sfn-agentforce-b2c-pack/` como base.
- Seguir CHANGELOG del pack (Day 1 → Day 5) para un sandbox nuevo.
- Template de agentscript: `packages/agentscript/AgentforceB2CCommerce/agentscript.md`

Variables críticas a configurar por sandbox:
```
authNamedCredential        # Named Credential para SLAS
shopperApiNamedCredential  # Named Credential para SCAPI
orgId                      # SF Org ID
siteId                     # B2C site ID
userLocale                 # default: es_ES
```

Variables mutables por sesión (no tocar en el agentscript):
```
authToken
customerId
convContextKey
```

### Service Agent genérico (MIAW)

- Crear Messaging Channel (type = InApp/Web) en Setup
- Routing: Omni-Channel Flow → agente (no queue directamente)
- Fallback Queue obligatorio para Omni routing
- Ver `/dsp-sf-agent-deployment` para el proceso completo de wiring

---

## Recursos relacionados

| Recurso | Ubicación | Uso |
|---|---|---|
| SF-Agent-Script | `packages/agentscript/SF-Agent-Script/` | Sintaxis, patterns, templates, debugging |
| AgentforceB2CCommerce | `packages/agentscript/AgentforceB2CCommerce/agentscript.md` | Plantilla agentscript B2C |
| sfn-agentforce-b2c-pack | `projects/sfn-agentforce-b2c-pack/` | Pack completo shopper agent SFN |
| SEChampions | `projects/SEChampions/` | Referencia Employee Agent + Loyalty |
| dsp-sf-agent-deployment | Plugin instalado | Wiring MIAW + SFN end-to-end |
| agentforce-adlc | Plugin instalado | Generate, test, observe, architecture |

---

## Evolución de esta skill

Al cerrar cada proyecto con un agente nuevo, añadir aquí:
1. Nuevos gotchas encontrados en campo
2. Patterns que funcionaron especialmente bien
3. Cambios de API o plataforma que afecten el workflow

Registrar el aprendizaje también en el vault: `/dsp-work-log`
