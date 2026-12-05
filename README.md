# Inventory Management API (Demo)

A REST API for tracking product inventory, built with Python, FastAPI, SQLite and Pydantic. It supports creating, reading, updating and deleting products, with input validation and a pytest suite.

This is a public demo. So all data is made up.

## Features

- CRUD endpoints for products, looked up by SKU (case-insensitive)
- Input validation with Pydantic: no empty SKU, color or description, and no negative quantity, cost or price
- Money stored as integer cents to avoid floating-point errors, and returned as dollars
- Duplicate SKUs rejected with a 409
- Quantity status ("Available" / "Sold Out") returned on create and update
- Automated tests that run against a temporary database

## Tech

Python, FastAPI, SQLite, Pydantic, pytest

## To Get started

You need Python 3.12.6 installed.

1. Clone the repo and enter the folder:

   ```
   git clone https://github.com/DerrellT/inventory-management-api-demo.git
   cd inventory-management-api-demo
   ```

2. Create and activate a virtual environment:

   ```
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

4. Create the database with sample data:

   ```
   python3 create_db.py
   ```

5. Start the API:

   ```
   uvicorn app:app --reload
   ```

6. Open http://127.0.0.1:8000/docs in a browser. FastAPI generates an interactive page where you can try every endpoint.

## Running the tests

```
pytest
```

The tests build a temporary database and delete it afterward, so they never touch `inventory.db`.

## Endpoints

| Method | Path | What it does |
|--------|------|--------------|
| GET | `/products/` | List all products |
| GET | `/products/{sku}` | Get one product by SKU |
| POST | `/products/` | Create a product |
| PUT | `/products/{sku}` | Update a product |
| DELETE | `/products/{sku}` | Delete a product |

A product has: `sku`, `color`, `quantity`, `cost_per_item`, `price` and `description`.

## Notes

- Prices are accepted and returned in dollars, with up to two decimal places, and stored internally as cents.
- If you change the database structure, `create_db.py` is written to be safe to run more than once.
