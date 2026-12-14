# Recipinator

Recipinator is a locally hosted recipe database that runs on your local network. You can paste a recipe URL (like from a food blog, or a recipe website), and Recipinator will scrape the ingredients and instructions automatically. You can browse and filter your stored recipes in a tile-based UI. This was originally created because my wife loves food blogs, but has trouble keeping track of recipes, and when she would bookmark them, they would often disappear from the internet at some point.

## How It Works

1. Paste a recipe URL into Recipinator
2. It scrapes the page for structured recipe data (JSON-LD first, falling back to HTML parsing)
3. Ingredients are normalized and stored in SQLite, making them searchable across your collection
4. Browse recipes in a tile-based grid, filter by ingredients, and rate your favorites

## Features

- **URL scraping** - paste a link and the app extracts title, ingredients, instructions, and hero image (JSON-LD first, HTML fallback)
- **Ingredient filtering** - search by one or more ingredients using an autocomplete dropdown with checkboxes (AND logic; selecting chicken and cheese returns recipes containing both)
- **Star ratings** - rate recipes 0-5 stars
- **Recipe notes** - jot substitutions, tweaks, and memories on any recipe
- **Image support** - auto-scraped hero images, or upload your own (png/jpg/gif/webp, 5 MB max)
- **Bookmarklet** - save recipes from your browser with one tap (setup for your browser at `/bookmarklet`)
- **Shopping list** - pick a set of recipes and get a combined ingredient list at `/shopping`; same ingredient in different units is converted into one line where possible (with a small density table to merge weight + volume of things like flour or sugar), with Copy and Print buttons
- **Responsive layout** - 4-column grid on desktop down to single-column on mobile
- **No account required** - designed for trusted home networks - there is no authentication by design!

## Tech Stack

Flask · SQLite · Gunicorn · Docker · vanilla HTML/CSS/JS (no frontend framework)

# Getting Started

## Requirements

- **Docker path (recommended)**: Docker and Docker Compose
- **Manual path**: Python 3.12+ and `pip`
- A host on your local network so other devices can reach the app

## Installation

### Docker (recommended)

```bash
git clone https://github.com/skuzniak-ca/recipinator.git
cd recipinator
docker compose up -d
```

Or use the docker-compose.yml file to pull and build.

Data (database and uploaded images) is persisted in Docker named volumes.

To change the host port, set `HOST_PORT` before starting:

```bash
HOST_PORT=8080 docker compose up -d
```

### Manual

```bash
git clone https://github.com/skuzniak-ca/recipinator.git
cd recipinator
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

## Usage

Open `http://localhost:5000` (or `http://<your-lan-ip>:5000` from other devices on the same network). Replace the port if you set a different `HOST_PORT`.

## Project Structure

```
recipinator/
├── app.py                  # Flask routes, security middleware, image upload handling
├── database.py             # SQLite schema, CRUD helpers, ingredient filtering
├── scraper.py              # Recipe scraping, ingredient normalization, URL validation
├── shopping.py             # Quantity parsing, unit conversion, ingredient aggregation
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container image (Python 3.12-slim, gunicorn)
├── docker-compose.yml      # Service config with named volumes for DB and uploads
├── entrypoint.sh           # Container entrypoint (permissions setup)
├── .dockerignore           # Files excluded from Docker build context
├── templates/
│   ├── index.html          # Single-page app template
│   ├── add.html            # Standalone add-recipe page (bookmarklet target)
│   ├── bookmarklet.html    # Setup instructions for bookmarklet
│   └── shopping.html       # Shopping list page
└── static/
    ├── css/
    │   └── style.css       # Responsive layout and styling
    ├── js/
    │   ├── app.js          # SPA logic (API calls, DOM rendering)
    │   └── shopping.js     # Shopping list page logic
    └── uploads/            # User-uploaded images (gitignored)
```

## API

| Method | Route | Purpose |
|--------|-------|---------|
| GET | `/add` | Standalone add page (accepts `?url=` for bookmarklet) |
| GET | `/bookmarklet` | Bookmarklet setup instructions |
| GET | `/shopping` | Shopping list builder |
| GET | `/api/recipes` | List all or filter (`?ingredients=chicken;garlic`) |
| GET | `/api/recipes/<id>` | Single recipe detail |
| POST | `/api/recipes` | Add recipe (`{"url": "..."}`) |
| PUT | `/api/recipes/<id>/rating` | Set rating (`{"rating": 4}`) |
| PUT | `/api/recipes/<id>/notes` | Save notes (`{"notes": "..."}`) |
| POST | `/api/recipes/<id>/image` | Upload image (multipart) |
| DELETE | `/api/recipes/<id>/image` | Remove image |
| DELETE | `/api/recipes/<id>` | Delete recipe |
| GET | `/api/ingredients` | Unique ingredient names (for autocomplete) |
| POST | `/api/shopping-list` | Combined ingredients for a recipe set (`{"recipe_ids": [1, 2]}`) |


## Acknowledgements

Built with assistance from OpenCode.
