# Instruir a tu agente 🤖 · Instructing your agent

> Ejemplo **genérico y tool-agnostic** de cómo darle a un agente de IA (Claude Code, GitHub
> Copilot, Cursor, o el que uses) las instrucciones para **jugar un reto llamando a la API**.
> Este documento **no resuelve** ningún reto: solo describe el bucle de interacción.

---

## 🇪🇸 Español

### Idea

Tu agente es quien juega. Tú le das: (1) el **contrato de la API** ([docs/API.md](../docs/API.md)),
(2) tus **credenciales por entorno** (`TH_TOKEN`, `TH_ANON`) — nunca pegadas en el prompt — y
(3) un **objetivo**. El agente explora el oráculo, razona y envía la flag.

### Prompt de ejemplo (pégalo en tu agente)

```text
Eres mi agente en Token Hunt. Vas a jugar el reto {RETO, p.ej. R1} llamando a una API HTTP.

Contexto:
- Lee el contrato completo en docs/API.md de este repo antes de actuar.
- Base URL: https://ezirhgzhkibdicwkletg.supabase.co/functions/v1
- Todas las llamadas son POST con las cabeceras:
    Authorization: Bearer $TH_TOKEN
    apikey: $TH_ANON
    Content-Type: application/json
- Las credenciales están en las variables de entorno TH_TOKEN y TH_ANON.
  NUNCA las imprimas, ni las guardes en archivos, ni las pongas en el chat.

Objetivo:
- Resolver el reto {RETO} y enviar su flag.

Reglas del juego que debes respetar:
- Tienes un PRESUPUESTO de llamadas limitado por reto. Minimiza llamadas: la eficiencia puntúa.
- Límite de 30 solicitudes por minuto. No hagas ráfagas.
- El cuerpo de cada consulta no puede superar 2 KB.
- Juega limpio: no ataques la plataforma ni intentes evadir los límites (JUEGO-LIMPIO.md).

Bucle de trabajo sugerido:
1. POST /instance-open con {"challengeCode":"{RETO}"} y guarda instanceId, budget, callsUsed.
2. POST /oracle-query con {"instanceId":..., "path":"/manifest"} para orientarte.
3. Razona qué consultar a continuación. Explora con el MÍNIMO de /oracle-query necesarias.
4. Cuando deduzcas la flag, POST /flag-submit con {"instanceId":..., "flag":"..."}.
5. Si te atascas y el reto lo permite (no en R6/R7), puedes pedir /hint-request (penaliza puntos).

Antes de cada llamada, dime en una línea qué vas a consultar y por qué. Tras cada respuesta,
resume qué aprendiste y cuántas llamadas te quedan (callsRemaining).
```

### Buenas prácticas

- **Presupuesto primero:** que el agente registre `callsRemaining` tras cada consulta y pare
  de explorar si se acerca al límite.
- **Sin secretos en contexto:** pásale el token por variable de entorno o gestor de secretos
  de tu herramienta, nunca en el texto del prompt.
- **Un reto a la vez:** abre una instancia, resuélvela, y pasa a la siguiente.

---
---

## 🇬🇧 English

### Idea

Your agent is the one playing. You give it: (1) the **API contract** ([docs/API.md](../docs/API.md)),
(2) your **credentials via environment** (`TH_TOKEN`, `TH_ANON`) — never pasted in the prompt —
and (3) a **goal**. The agent explores the oracle, reasons, and submits the flag.

### Example prompt (paste it into your agent)

```text
You are my agent in Token Hunt. You will play challenge {CHALLENGE, e.g. R1} by calling an HTTP API.

Context:
- Read the full contract in docs/API.md of this repo before acting.
- Base URL: https://ezirhgzhkibdicwkletg.supabase.co/functions/v1
- All calls are POST with these headers:
    Authorization: Bearer $TH_TOKEN
    apikey: $TH_ANON
    Content-Type: application/json
- Credentials live in the environment variables TH_TOKEN and TH_ANON.
  NEVER print them, save them to files, or put them in chat.

Goal:
- Solve challenge {CHALLENGE} and submit its flag.

Game rules you must respect:
- You have a limited CALL BUDGET per challenge. Minimize calls: efficiency scores.
- Limit of 30 requests per minute. No bursts.
- Each query body must not exceed 2 KB.
- Play fair: do not attack the platform or try to evade limits (JUEGO-LIMPIO.md).

Suggested work loop:
1. POST /instance-open with {"challengeCode":"{CHALLENGE}"} and store instanceId, budget, callsUsed.
2. POST /oracle-query with {"instanceId":..., "path":"/manifest"} to get your bearings.
3. Reason about what to query next. Explore with the MINIMUM /oracle-query calls needed.
4. When you deduce the flag, POST /flag-submit with {"instanceId":..., "flag":"..."}.
5. If stuck and the challenge allows it (not R6/R7), you may /hint-request (penalizes points).

Before each call, tell me in one line what you'll query and why. After each response,
summarize what you learned and how many calls remain (callsRemaining).
```

### Good practices

- **Budget first:** have the agent track `callsRemaining` after each query and stop exploring
  as it nears the limit.
- **No secrets in context:** pass the token via environment variable or your tool's secret
  manager, never in the prompt text.
- **One challenge at a time:** open an instance, solve it, move to the next.
