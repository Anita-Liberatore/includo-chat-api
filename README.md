# IncluDO Chat API — Mock Data

Static JSON dataset for a Vue.js chat MVP between students and artisan coaches.

## Endpoints

```
GET https://raw.githubusercontent.com/Anita-Liberatore/includo-chat-api/master/coaches.json
GET https://raw.githubusercontent.com/Anita-Liberatore/includo-chat-api/master/conversations.json
```

Both endpoints are public, require no authentication, and return plain JSON.

## Usage

```js
const BASE = 'https://raw.githubusercontent.com/Anita-Liberatore/includo-chat-api/master'

const [coaches, conversations] = await Promise.all([
  fetch(`${BASE}/coaches.json`).then(r => r.json()),
  fetch(`${BASE}/conversations.json`).then(r => r.json()),
])
```

---

## `coaches.json` — schema

An array of **10 artisan coaches**.

```json
{
  "id": 1,
  "name": "Marco Ferretti",
  "craft": "Ceramics",
  "avatar": "https://images.unsplash.com/...",
  "bio": "Ceramista con 15 anni di esperienza...",
  "location": "Faenza, RA",
  "rating": 4.9,
  "students": 34,
  "online": true,
  "lastSeen": "2026-05-14T09:15:00Z"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | number | Unique identifier |
| `name` | string | Full name |
| `craft` | string | Artisan speciality |
| `avatar` | string | Portrait image URL (Unsplash) |
| `bio` | string | Short biography |
| `location` | string | City and province |
| `rating` | number | Average rating (1–5) |
| `students` | number | Total students coached |
| `online` | boolean | Current online status |
| `lastSeen` | string | ISO 8601 timestamp |

---

## `conversations.json` — schema

An array of **10 conversations**, one per coach.

```json
{
  "coachId": 1,
  "messages": [
    {
      "id": 1,
      "from": "coach",
      "text": "Ciao! Sono Marco...",
      "timestamp": "2026-05-10T10:00:00Z"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `coachId` | number | Reference to the coach `id` |
| `messages` | array | Ordered list of messages |
| `messages[].id` | number | Message identifier |
| `messages[].from` | string | `"user"` or `"coach"` |
| `messages[].text` | string | Message content |
| `messages[].timestamp` | string | ISO 8601 timestamp |

---

## Auto-reply behaviour

> This is **not** in the JSON data — it must be implemented client-side.

When the user sends a new message, the coach replies after **5 seconds** with:

```
"Ciao! Grazie per avermi scritto"
```

Implement with `setTimeout`:

```js
setTimeout(() => {
  messages.value.push({
    id: Date.now(),
    from: 'coach',
    text: 'Ciao! Grazie per avermi scritto',
    timestamp: new Date().toISOString(),
  })
}, 5000)
```

---

## Coaches included

| # | Name | Craft | Location |
|---|------|-------|----------|
| 1 | Marco Ferretti | Ceramics | Faenza, RA |
| 2 | Sofia Ricci | Textile & Weaving | Biella, BI |
| 3 | Luca Bianchi | Woodworking | Trento, TN |
| 4 | Elena Marino | Jewelry | Vicenza, VI |
| 5 | Antonio Esposito | Leather Goods | Napoli, NA |
| 6 | Chiara Lombardi | Glassblowing | Murano, VE |
| 7 | Roberto De Luca | Blacksmithing | Perugia, PG |
| 8 | Valentina Costa | Bookbinding | Bologna, BO |
| 9 | Davide Conti | Shoemaking | Firenze, FI |
| 10 | Giulia Moretti | Candle Making | Torino, TO |
