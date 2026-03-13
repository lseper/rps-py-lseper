# Rock Paper Scissors API

A simple REST API for playing Rock Paper Scissors, built with FastAPI and backed by a local JSON file.

## Prerequisites

- Python 3.12+ (required for `str | None` union syntax)

## Installation

```bash
git clone <repo-url> && cd rps-py-lseper
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running the Server

```bash
uvicorn main:app --reload
```

The server starts at `http://localhost:8000`. Interactive API docs are available at `/docs` (Swagger UI) and `/redoc`.

## API Reference

### Create a Game

```
POST /games
```

```bash
curl -s -X POST http://localhost:8000/games \
  -H "Content-Type: application/json"
```

Response (`201 Created`):

```json
{
    "id": "a1b2c3d4e5f6a7b8",
    "player1_move": null,
    "player2_move": null,
    "status": "waiting",
    "winner": null,
    "created_at": "2025-01-15T12:00:00+00:00"
}
```

### Make a Move

```
POST /games/{game_id}/moves
```

| Field    | Type   | Description                          |
| -------- | ------ | ------------------------------------ |
| `player` | int    | Player number (`1` or `2`)           |
| `choice` | string | One of `rock`, `paper`, or `scissors`|

```bash
curl -s -X POST http://localhost:8000/games/{game_id}/moves \
  -H "Content-Type: application/json" \
  -d '{"player": 1, "choice": "rock"}'
```

Response (`200 OK`):

```json
{
    "id": "a1b2c3d4e5f6a7b8",
    "player1_move": "rock",
    "player2_move": null,
    "status": "waiting",
    "winner": null,
    "created_at": "2025-01-15T12:00:00+00:00"
}
```

When both players have moved, `status` becomes `"complete"` and `winner` is set to `"player1"`, `"player2"`, or `"draw"`.

## Project Structure

```
rps-py-lseper/
├── main.py              # FastAPI application entry point
├── requirements.txt     # Python dependencies
├── app/
│   ├── __init__.py
│   ├── models.py        # Pydantic models (Game, MakeMoveRequest)
│   ├── router.py        # API route definitions
│   └── service.py       # Game logic and JSON file persistence
└── var/
    └── data/
        └── games.json   # Auto-created game data store
```
