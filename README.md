# Batch Return Check

Check a single OpenAI Batch API request manifest for missing or duplicate custom IDs and invalid request envelopes before uploading it. Requires Python 3.9+. Run locally with `python3 check.py requests.jsonl`. A clean input exits 0, invalid contents exit 1, and a file access failure exits 2. The provider separately validates model and endpoint-specific payloads.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: vova12345678910/batch-return-check@6c075eb486b358181e104a0818b474313fccca33
    with:
      manifest: requests.jsonl
```

[Try the out-of-order results example in your browser](https://developer-release-checks.peakedart9.chatgpt.site/batch-return/).

## Reconcile a finished batch

Batch Return Ledger matches the downloaded output and error files to their original request IDs. It writes local HTML and JSON reports and can export the original bodies of retry candidates. Missing IDs stay out of that export.

[![Verify](https://github.com/vova12345678910/batch-return-check/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/vova12345678910/batch-return-check/actions/workflows/verify.yml)

[View the HTML report produced by the paid example](https://developer-release-checks.peakedart9.chatgpt.site/samples/batch-example.html).

**Sample guarantee.** On Python 3.9+, the included four-request fixture produces two completions, one expired retry candidate and one missing request.

[Get Batch Return Ledger · $39 perpetual organization license](https://app.lava.top/products/ba0be869-d50e-4cc5-a21f-a187ae6cd60f)

[Batch API file formats](https://developers.openai.com/api/docs/guides/batch)
