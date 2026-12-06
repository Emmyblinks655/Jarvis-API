# Jarvis-API

Jarvis Personal AI API is a small FastAPI service (title `Jarvis Personal AI API`, version `1.0`). It answers a prompt with Google Gemini `gemini-1.5-pro`, can attach a DuckDuckGo instant-answer snippet, and keeps a list of notes in process memory.

Every route is open. Any client that can reach the server can chat, save notes, and read every saved note.

## What it does

**Chat.** `POST /chat` builds one text prompt and sends it to Gemini:

1. The last 10 saved notes, labeled as user memories. Older notes stay in the store and are omitted from the model prompt.
2. When `use_web` is true, one DuckDuckGo Instant Answer lookup for the prompt. If `AbstractText` is present, that text is included as web search context. An empty abstract adds nothing. If the lookup raises, the prompt includes the line `(web search failed)`.
3. The user prompt, labeled as the user request.

The model call uses `GEMINI_API_KEY`, posts to the Gemini `generateContent` endpoint for `gemini-1.5-pro`, and times out after 30 seconds. The reply is chosen like this:

- When `candidates` is a non-empty list, the handler reads `candidates[0].content[0].text`. If that lookup raises, `response` is the whole JSON body.
- When `candidates` is missing, empty, or not a list, `response` is the `output` field if that field is present, and otherwise the whole JSON body.

`memory_count` in the response is the total number of saved notes, including notes older than the 10 sent to the model.

If Gemini returns a JSON body, including an error payload, this route responds with HTTP 200 and puts that body in `response` when the paths above miss. HTTP 502 is returned when the call fails before a JSON body is parsed: a network error, a timeout, or a non-JSON body.

**Notes.** `POST /memory` appends a string to an in-memory list. `GET /memory` returns the full list. Notes live only in the process that accepted the request. A restart clears them. Separate worker processes do not share the list.

**Status.** `GET /` returns a fixed liveness payload.

FastAPI also serves interactive docs at `/docs` and `/redoc`, and the OpenAPI schema at `/openapi.json`.

## Environment variables

Set these in the environment before the process starts.

| Name | When it is required | Role |
| --- | --- | --- |
| `GEMINI_API_KEY` | `POST /chat` | Sent with the Gemini `generateContent` request. If it is unset, `POST /chat` returns HTTP 500 with detail `GEMINI_API_KEY not configured in environment variables.` |
| `PORT` | Deployments that use the Procfile | The Procfile passes `$PORT` to uvicorn. Application code leaves the listen port to that command. For a local run, pass the port on the uvicorn command line. |

`POST /memory`, `GET /memory`, and `GET /` do not read environment variables.

## Run locally

Use Python 3 and the packages in `requirements.txt` (`fastapi`, `uvicorn`, `requests`, `pydantic`). The file lists those packages without version pins.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set `GEMINI_API_KEY` in the environment, then start the app:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The examples below use `http://localhost:8000`.

## Deploy

`Procfile` defines one web process:

```
web: uvicorn main:app --host 0.0.0.0 --port $PORT
```

A platform that starts the `web` process from a Procfile runs that command. It binds to all interfaces on the platform-provided `PORT`. Set `GEMINI_API_KEY` in the platform environment before sending chat requests.

## Endpoints

### `GET /`

Liveness check. No request body.

```bash
curl http://localhost:8000/
```

```json
{"status": "online", "owner": "Casanova (Jarvis)"}
```

### `POST /chat`

Request body (JSON):

| Field | Type | Required | Default |
| --- | --- | --- | --- |
| `prompt` | string | yes | |
| `use_web` | boolean | no | `false` |

Chat using saved notes only:

```bash
curl -X POST http://localhost:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"prompt": "Summarize my notes", "use_web": false}'
```

Chat with a DuckDuckGo abstract included when the lookup returns one:

```bash
curl -X POST http://localhost:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"prompt": "What is the capital of France?", "use_web": true}'
```

Success:

```json
{"response": "<model text, or the model JSON when parsing falls through>", "memory_count": 0}
```

Errors:

| Status | When |
| --- | --- |
| 422 | Body fails validation (missing `prompt`, or a field has the wrong type). FastAPI's standard validation body. |
| 500 | `GEMINI_API_KEY` is unset. |
| 502 | The call to Gemini raises before a JSON body is parsed. `detail` starts with `Model request failed:`. |

### `POST /memory`

Append one note.

```bash
curl -X POST http://localhost:8000/memory \
  -H 'Content-Type: application/json' \
  -d '{"note": "Prefers short answers"}'
```

```json
{"status": "saved", "note": "Prefers short answers", "memory_count": 1}
```

A missing or non-string `note` returns HTTP 422.

### `GET /memory`

Return every saved note, oldest first. This list can be longer than the 10 notes included in a chat prompt.

```bash
curl http://localhost:8000/memory
```

```json
{"memories": ["Prefers short answers"]}
```

An empty store returns `{"memories": []}`.
