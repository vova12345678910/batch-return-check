# Four OpenAI batch requests, two successes, and one safe retry candidate

The first line of the output in this test belongs to the third request. A program that zips the input and output files together assigns both successful responses to the wrong inputs. The fix is to join records by `custom_id` within one batch and account for every input across the output and error files. [OpenAI Batch guide](https://platform.openai.com/docs/guides/batch)

Developer QA Studio makes Batch Return Check and sells its offline reconciliation tool. This AI-written case study reports a local run against synthetic fixtures. You can try the example without an account. [Interactive batch demo](https://developer-release-checks.peakedart9.chatgpt.site/batch-return/)

## Reproduce the failure on paper

The input IDs, in order, are `invoice`, `catalog`, `support`, and `returns`. The output file has two successful responses, first `support`, then `invoice`. A separate error record identifies `catalog` with code `batch_expired`. No record names `returns`.

| Input | Evidence in the downloads | Next decision |
| --- | --- | --- |
| invoice | Second output record, HTTP 200 | Keep its result and validate the application payload |
| catalog | Explicit expiry in the error file | Review the original body for a possible retry |
| support | First output record, HTTP 200 | Keep its result and validate the application payload |
| returns | Absent from both files | Check the terminal batch status and downloaded file IDs |

To reproduce the positional bug, pair the first input with the first output. That assigns the support result to the invoice. Pairing the second input with the second output mislabels the invoice result as the catalog result. Both pairings look complete if your test checks only the row count.

## Make the join fail visibly

Start with the IDs in the request manifest. Require exactly one occurrence of each. Read both downloaded files and reject unknown IDs and repeated result IDs, including an ID that appears in both files. Now walk the original IDs. Inspect each matched response or error, and retain an explicit missing state for each unmatched input. Reconciliation can finish even when the evidence is insufficient to retry a request.

For this fixture, the offline runner exported one retry candidate with the original body, belonging to `catalog`. It also listed the absent `returns` in the review report. To test your own reconciler, reverse the two output lines. The per-ID classifications should stay identical. Then insert a duplicate output row and confirm that the run flags the ambiguity. [Rendered sample report](https://developer-release-checks.peakedart9.chatgpt.site/samples/batch-example.html)

## What the fixture measured

On macOS 26.5.2 arm64 with Python 3.11.0, the median end-to-end CLI time was **40.2 ms** across 30 fresh processes after one warm-up, ranging from 36.7 to 45.9 ms. Each process read the same four requests, two outputs and one error and wrote HTML, JSON and the retry manifest to a fresh ZIP. All 30 runs exited 1, the documented signal to review incomplete work. Timing includes interpreter startup and local output. No API jobs ran during measurement.

To repeat with the included fixture in the Batch Return Ledger download, run this from its extracted folder with a fresh report filename:

```sh
python3 reconcile.py examples/requests.jsonl examples/outputs.jsonl \
  --errors examples/errors.jsonl --report review.zip --include-retry-inputs
```

The free Action checks a single manifest before upload. The $39 offline edition reconciles a finished batch and exports the reports used here. [Free Action](https://github.com/vova12345678910/batch-return-check) · [Batch Return Ledger checkout](https://app.lava.top/products/ba0be869-d50e-4cc5-a21f-a187ae6cd60f)
