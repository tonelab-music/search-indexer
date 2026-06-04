# search-indexer

Keeps the Algolia product index in sync with Tonelab Music's product catalog. Runs as an AWS Lambda consuming change-data-capture events from the products database.

## Stack

- **Language**: Python 3.12
- **Search**: Algolia (`algoliasearch`)
- **Event source**: AWS Lambda (SQS trigger, DynamoDB Streams)
- **CI/CD**: GitHub Actions → AWS Lambda

## How it works

1. Product create/update/delete events arrive via SQS
2. Worker fetches enriched product data (with stock levels from `inventory-service`)
3. Record is upserted or deleted in Algolia
4. Algolia relevance config (facets, ranking) managed in `src/indexer/schema.py`

## Local development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m src.indexer.worker --dry-run   # process events without writing to Algolia
```

## Environment variables

| Variable | Description |
|---|---|
| `ALGOLIA_APP_ID` | Algolia application ID |
| `ALGOLIA_ADMIN_KEY` | Algolia admin API key |
| `ALGOLIA_INDEX_NAME` | Target index name (e.g. `products_production`) |
| `INVENTORY_API_URL` | Base URL for inventory-service |
| `SQS_QUEUE_URL` | Source queue for CDC events |

## Project structure

```
src/
  indexer/
    worker.py       # Lambda handler + local poll loop
    client.py       # Algolia client wrapper
    schema.py       # Index settings (facets, ranking, synonyms)
  connectors/       # Inventory-service, product DB clients
  models/           # Pydantic schemas for product records
  utils/            # Retry logic, logging helpers
tests/
  test_worker.py
  test_schema.py
```
