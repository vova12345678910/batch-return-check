# Batch Return Check

Check one OpenAI Batch API request manifest for missing or duplicate custom IDs and invalid request envelopes before uploading it. Requires Python 3.9+. Run locally with `python3 check.py requests.jsonl`. A clean input exits 0, invalid contents exit 1, and a file access failure exits 2. This check covers the request envelope; the provider validates model and endpoint-specific payloads.

[Try the out-of-order results example](https://developer-release-checks.peakedart9.chatgpt.site/batch-return/).

Batch Return Ledger ($39, one organization) reconciles the downloaded output and error files. The included fixture produces two completions, one expired retry candidate and one missing record. It writes local HTML and JSON reports and can export a reviewed retry candidate manifest.

[Batch API file formats](https://developers.openai.com/api/docs/guides/batch)
