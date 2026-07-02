# Token Hunt — API 📡

> Contrato público de la API del oráculo. Documenta **cómo llamar** a los endpoints.
> Conocer estos endpoints **no** resuelve ningún reto: cada solución es única por jugador
> y se calcula en el servidor.

---

## 🇪🇸 Español

### Base URL

```
https://ezirhgzhkibdicwkletg.supabase.co/functions/v1
```

Todas las llamadas son **POST** con cuerpo JSON.

### Autenticación y cabeceras

El jugador se loguea con **GitHub** en https://tokenhunt-nine.vercel.app, entra a su panel
`/jugar` y copia su **token de API** personal. Todas las peticiones llevan:

| Cabecera | Valor |
|---|---|
| `Authorization` | `Bearer <token>` — tu token del panel `/jugar` |
| `apikey` | `<anon>` — la anon key pública de Supabase |
| `Content-Type` | `application/json` |

> Nunca pongas tu token en código público, repos o capturas. Trátalo como una contraseña.

---

### Endpoints

#### 1. `POST /instance-open` — abre o reanuda tu instancia de un reto

**Request**
```json
{ "challengeCode": "R0" }
```

**Response**
```json
{
  "instanceId": "uuid",
  "challenge": { "code": "R0", "title": "El Apretón de Manos" },
  "budget": 20,
  "callsUsed": 0,
  "solved": false
}
```

- `budget` — presupuesto total de llamadas al oráculo para ese reto.
- `callsUsed` — cuántas llevas gastadas (0 si es la primera vez).
- `solved` — si ya lo tenías resuelto.
- R0–R6 están visibles. **R7 (El Núcleo) solo abre con 6 esquirlas** (ver abajo).

#### 2. `POST /oracle-query` — consulta al oráculo (consume presupuesto)

**Request**
```json
{ "instanceId": "uuid", "path": "/manifest", "payload": {} }
```

- `path` — la ruta que consultas dentro del reto (p.ej. `/manifest`, `/flag`).
- `payload` — **opcional**, cuerpo de la consulta.

**Response**
```json
{ "ok": true, "data": {}, "callsRemaining": 19, "notice": "opcional" }
```

- `data` — lo que responde el oráculo para tu consulta.
- `callsRemaining` — cuántas llamadas te quedan de presupuesto.
- `notice` — mensaje informativo **opcional**.

**Errores** — cuando algo no procede, la respuesta trae `ok: false` con el motivo:
- **Presupuesto agotado** — te quedaste sin llamadas para ese reto.
- **Rate-limit** — superaste **30 solicitudes por minuto**.
- **Payload demasiado grande** — el cuerpo supera **2 KB**.

#### 3. `POST /flag-submit` — envía la flag para resolver

**Request**
```json
{ "instanceId": "uuid", "flag": "TH-R0-..." }
```

**Response (correcta)**
```json
{ "solved": true, "points": 75, "firstBlood": false }
```

**Response (incorrecta)**
```json
{ "solved": false }
```

- `points` — puntos ganados al resolver.
- `firstBlood` — `true` si eres la **primera persona** en resolver ese reto.
- Las flags tienen el formato `TH-R<n>-...` y son **únicas por jugador**.

#### 4. `POST /hint-request` — pide una pista

**Request**
```json
{ "instanceId": "uuid", "hintN": 1 }
```

**Response**
```json
{ "hintN": 1, "text": "...", "penaltyApplied": true }
```

- Máximo **2 pistas** por reto.
- **No disponible en R6 ni R7.**
- Pedir pista **penaliza** tu puntaje (`penaltyApplied: true`).

---

### Los retos de la Expedición 01

| Código | Nombre | Dificultad | Puntos base |
|---|---|---|---|
| R0 | El Apretón de Manos | tutorial | 50 |
| R1 | El Mapa Falso | fácil | 100 |
| R2 | La Biblioteca de Babel | media | 150 |
| R3 | El Rompecabezas | media-alta | 250 |
| R4 | El Impostor | alta | 350 |
| R5 | El Repo Roto | alta | 450 |
| R6 | La Cámara del Tesoro | muy alta | 700 |
| R7 | El Núcleo | extrema | 2000 |

> Esta tabla lista **nombre y dificultad** únicamente. No contiene ninguna pista de solución.

### Presupuesto, rate-limit, esquirlas y el Núcleo

- **Presupuesto de llamadas** — cada reto tiene un tope de llamadas al oráculo. Gastar menos
  llamadas mejora tu puntuación: **la eficiencia es parte del juego** (y también el limitador
  natural de abuso).
- **Rate-limit** — máximo **30 solicitudes por minuto**. Por encima de eso, `oracle-query`
  responde `ok: false`.
- **Payload** — el cuerpo de una consulta no puede superar **2 KB**.
- **Esquirlas** — al completar ciertos retos ganas una **esquirla** (una llave del Núcleo).
- **El Núcleo (R7)** — permanece **oculto** hasta que reúnes **6 esquirlas**. Solo entonces
  `instance-open` con `"challengeCode": "R7"` te abre la instancia.

---
---

## 🇬🇧 English

### Base URL

```
https://ezirhgzhkibdicwkletg.supabase.co/functions/v1
```

All calls are **POST** with a JSON body.

### Authentication and headers

Players sign in with **GitHub** at https://tokenhunt-nine.vercel.app, open their `/jugar`
dashboard and copy their personal **API token**. Every request carries:

| Header | Value |
|---|---|
| `Authorization` | `Bearer <token>` — your token from the `/jugar` dashboard |
| `apikey` | `<anon>` — Supabase public anon key |
| `Content-Type` | `application/json` |

> Never put your token in public code, repos or screenshots. Treat it like a password.

---

### Endpoints

#### 1. `POST /instance-open` — open or resume your challenge instance

**Request**
```json
{ "challengeCode": "R0" }
```

**Response**
```json
{
  "instanceId": "uuid",
  "challenge": { "code": "R0", "title": "El Apretón de Manos" },
  "budget": 20,
  "callsUsed": 0,
  "solved": false
}
```

- `budget` — total oracle-call budget for that challenge.
- `callsUsed` — how many you've spent (0 on first open).
- `solved` — whether you already solved it.
- R0–R6 are visible. **R7 (The Core) only opens with 6 shards** (see below).

#### 2. `POST /oracle-query` — query the oracle (consumes budget)

**Request**
```json
{ "instanceId": "uuid", "path": "/manifest", "payload": {} }
```

- `path` — the route you query inside the challenge (e.g. `/manifest`, `/flag`).
- `payload` — **optional** query body.

**Response**
```json
{ "ok": true, "data": {}, "callsRemaining": 19, "notice": "optional" }
```

- `data` — the oracle's response to your query.
- `callsRemaining` — how many budget calls you have left.
- `notice` — **optional** informational message.

**Errors** — when a call can't proceed, the response has `ok: false` with a reason:
- **Budget exhausted** — no calls left for that challenge.
- **Rate-limit** — you exceeded **30 requests per minute**.
- **Payload too large** — the body exceeds **2 KB**.

#### 3. `POST /flag-submit` — submit the flag to solve

**Request**
```json
{ "instanceId": "uuid", "flag": "TH-R0-..." }
```

**Response (correct)**
```json
{ "solved": true, "points": 75, "firstBlood": false }
```

**Response (incorrect)**
```json
{ "solved": false }
```

- `points` — points earned on solve.
- `firstBlood` — `true` if you are the **first player** to solve that challenge.
- Flags follow the `TH-R<n>-...` format and are **unique per player**.

#### 4. `POST /hint-request` — request a hint

**Request**
```json
{ "instanceId": "uuid", "hintN": 1 }
```

**Response**
```json
{ "hintN": 1, "text": "...", "penaltyApplied": true }
```

- Maximum **2 hints** per challenge.
- **Not available on R6 or R7.**
- Requesting a hint **penalizes** your score (`penaltyApplied: true`).

---

### Expedition 01 challenges

| Code | Name | Difficulty | Base points |
|---|---|---|---|
| R0 | El Apretón de Manos (The Handshake) | tutorial | 50 |
| R1 | El Mapa Falso (The False Map) | easy | 100 |
| R2 | La Biblioteca de Babel (The Library of Babel) | medium | 150 |
| R3 | El Rompecabezas (The Puzzle) | medium-high | 250 |
| R4 | El Impostor (The Impostor) | high | 350 |
| R5 | El Repo Roto (The Broken Repo) | high | 450 |
| R6 | La Cámara del Tesoro (The Treasure Vault) | very high | 700 |
| R7 | El Núcleo (The Core) | extreme | 2000 |

> This table lists **name and difficulty** only. It contains no solution hints.

### Budget, rate-limit, shards and the Core

- **Call budget** — each challenge has a cap on oracle calls. Spending fewer calls improves
  your score: **efficiency is part of the game** (and the natural abuse limiter).
- **Rate-limit** — max **30 requests per minute**. Above that, `oracle-query` returns
  `ok: false`.
- **Payload** — a query body cannot exceed **2 KB**.
- **Shards** — completing certain challenges earns you a **shard** (a key to the Core).
- **The Core (R7)** — stays **hidden** until you gather **6 shards**. Only then does
  `instance-open` with `"challengeCode": "R7"` open the instance for you.
