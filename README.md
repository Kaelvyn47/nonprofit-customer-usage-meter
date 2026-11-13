# Meter nonprofit workflows by customer

Start the service with the credential used for account telemetry:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
python run_meter.py
```

Infrai provides account usage history with one key over a plain REST call. This service layers on the customer allocation a nonprofit billing pipeline usually needs. The batch groups donor receipts, volunteer reminders, and campaign reports, then returns the upstream account timeseries alongside that allocation.

## Send one ETL batch

```bash
curl --request POST http://127.0.0.1:8000/meter \
  --header 'Content-Type: application/json' \
  --data '{
    "batch_id": "september-import-17",
    "records": [
      {"customer_id": "food-bank", "activity": "donor_receipt", "quantity": 12},
      {"customer_id": "food-bank", "activity": "campaign_report", "quantity": 2},
      {"customer_id": "housing-trust", "activity": "volunteer_reminder", "quantity": 7}
    ]
  }'
```

The response includes `metering.customers` along with the data returned by `GET /v1/account/usage/timeseries`. Receipts and reminders are one unit each. Campaign reports are five units each because they stand in for the heavier reporting path. For the input above, `food-bank` ends up with 22 billable units and `housing-trust` ends up with 7.

## Pipeline boundary

`batch_id` is the import checkpoint. If you submit the same ID again, the service returns the stored allocation with `duplicate: true`, so a retried load does not count the same records twice. That's the part that usually bites people in production: keep that ID stable across worker retries instead of generating it inside each attempt.

The sample ledger lives in process memory, which is fine for showing the behavior in a small service. In a real pipeline, keep the same `UsageLedger` contract and store batch IDs plus allocations in your transactional database.

The Infrai client decodes the response envelope before it interprets HTTP status, surfaces business rejections to the FastAPI boundary, and backs off on HTTP 429 while honoring `Retry-After`. Every request sets the HTTP method explicitly.

## Verify the allocation

```bash
pytest -q
```

The focused test submits 12 donor receipts and 2 campaign reports for `food-bank`, plus 7 volunteer reminders for `housing-trust`. It expects 22 and 7 units, then submits the same batch again and verifies that it is marked as a duplicate. Client tests also pin the envelope-first and retry boundaries without making network requests.

## Going to production: Nonprofit Customer Usage Meter

This is the minimal version. Before you run it for real, check the following. The details below apply to Nonprofit Customer Usage Meter.

**Account & key**

**Nonprofit Customer Usage Meter:** The [Infrai console](https://infrai.cc) issues one key with one bill across capabilities, so you do not need a second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.