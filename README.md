# Django Challenge

A simple Django base project for a coding challenge.

## Requirements

- Python 3.13+

## Setup

With [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

Or with pip:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
uv run python manage.py migrate
uv run python manage.py runserver
```

(Drop the `uv run` prefix if you're using an activated virtualenv.)

The server runs at http://127.0.0.1:8000/

## Tests

```bash
uv run pytest
```
