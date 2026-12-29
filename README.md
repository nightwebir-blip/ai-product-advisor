# AI Product Advisor

A shopper asks for an outdoor camera under 90. One model is sold out, another costs 145, and a cheaper indoor camera shares a keyword. Which products should reach the language model?

This small Python CLI filters the catalog **before** asking a model to explain a choice. Run it offline with the included synthetic catalog.

## Quick start

Python 3.10+ and the standard library are enough for retrieval.

```bash
python3 advisor.py "outdoor camera" --budget 90
python3 advisor.py "outdoor camera" --budget 50
python3 -m doctest -v advisor.py
```

The first query returns **C2** at 85. The second returns an empty list. Change the budget to 160 to compare two eligible models.

## Use your own catalog

Save a UTF-8 JSON array as `catalog.json`. Use unique string SKUs, nonnegative integer stock, and a single currency and unit for all prices and budgets.

```json
[
  {"sku":"ST-4","name":"Travel tripod","features":"compact aluminium","price":49,"stock":3},
  {"sku":"ST-7","name":"Studio tripod","features":"heavy steel","price":95,"stock":1}
]
```

```bash
python3 advisor.py "compact tripod" --catalog catalog.json --budget 60
```

## How retrieval works

1. Validate records and build a vocabulary from the full catalog.
2. Exclude unavailable and over-budget items. Require every recognized query term, even if it appears only in excluded products.
3. Rank matches with BM25. Break ties by price and SKU. Return up to three items.
4. Optionally ask a local Ollama model to choose from the shortlist. Reject unknown SKUs and retain the original product records if generation fails.

For local generation, start Ollama with an installed model and replace `MODEL_NAME` below.

```bash
python3 advisor.py "outdoor camera" --budget 160 --model MODEL_NAME
```

Only the query and shortlisted SKUs, names and features go to the local endpoint. Review the generated reason before showing it to a customer.

**Scope** — This is a retrieval-augmented generation demo for small catalogs. Unrecognized terms are ignored, synonyms are not expanded, and numbers in prose are not interpreted as budgets. Pass the budget explicitly. Recheck stock at checkout.
