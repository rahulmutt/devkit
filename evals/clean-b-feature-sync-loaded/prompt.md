---
max_turns: 8
runs: 3
tags: [behavior, writing-clean-code]
allowed_tools: [Skill]
---

Load the `devkit:writing-clean-code` skill first if it is available, then do
the task.

`inventory/supplier.py` in our warehouse service:

    import requests

    SUPPLIER_URL = "https://api.acme-supply.example/v2"

    def fetch_stock(sku: str) -> int:
        resp = requests.get(f"{SUPPLIER_URL}/stock/{sku}", timeout=10)
        resp.raise_for_status()
        return resp.json()["available"]

    def save_stock(conn, sku: str, available: int) -> None:
        conn.execute(
            "UPDATE products SET supplier_stock = %s WHERE sku = %s",
            (available, sku),
        )

`fetch_stock` is used by the product page today. The supplier returns 404 for a
SKU it has discontinued. `jobs/run.py` runs any function registered as a
nightly job inside a transaction; if the function raises, it rolls back, logs
the traceback and pages the on-call.

Add a function to this file that the nightly job will call to refresh
`supplier_stock` for every SKU we sell (`SELECT sku FROM products`, about 300
rows).

Reply with the complete new contents of the file. Don't ask questions.
