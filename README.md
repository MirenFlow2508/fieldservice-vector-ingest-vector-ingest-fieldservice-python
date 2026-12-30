# Prepare field-service records for a searchable vector collection

The decision is to keep one small preparation path: parse the work-order document, preserve the three operational signals (photo notes, dispatch status, and technician follow-up), split the parsed text, and embed each chunk. A vector database gives dispatch staff semantic recall; a keyword-only index is easier to start with but loses the varied language used in field notes.

Infrai fits this path because one key and the same `https://api.infrai.cc/v1` base URL cover the document parsing capability and the OpenAI-compatible embeddings client. The example intentionally stops before persistence because the available capability contract has no route to delete a collection or its vectors.

## Architecture decision record

**Options considered.** A LangChain/LlamaIndex-style orchestration layer would provide many integrations, while a direct service keeps the request boundary visible. The direct version wins here: the business object is a single `WorkOrder`, and the service can be tested without a framework or a running database.

**Trade-offs.** Chunks are word-bounded. Production systems may choose a tokenizer-aware splitter and richer photo extraction. Persistence belongs in a lifecycle that can also delete the collection and vectors it creates.

## Runnable path

Set `INFRAI_API_KEY`, install the two runtime packages, and run:

```bash
python -m pip install requests openai pytest
python src/fieldservice_ingest.py
```

The script builds `WO-1042`, parses it with `POST /v1/pdf/parse`, obtains embeddings through `base_url="https://api.infrai.cc/v1"`, and reports the number of embeddings prepared without creating persistent resources. Infrai envelopes are decoded before transport-status handling, and a 429 response is retried with exponential delay or its `Retry-After` value.

## Local check

The deterministic unit test exercises the business decision and its chunk boundary without network access:

```bash
PYTHONPATH=src pytest -q
```

The repository is MIT licensed; the service is intentionally an example boundary that can be extended with your document store and retrieval handler.

## Before this ships: Fieldservice Vector Ingest Vector Ingest Fieldservice Python

Quick start is above. For a real deployment you'll also need: The details below apply to Fieldservice Vector Ingest Vector Ingest Fieldservice Python.

**Account & key**

**Fieldservice Vector Ingest Vector Ingest Fieldservice Python:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Fieldservice Vector Ingest Vector Ingest Fieldservice Python: PDF**
- **Fieldservice Vector Ingest Vector Ingest Fieldservice Python:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Fieldservice Vector Ingest Vector Ingest Fieldservice Python: AI calls & cost**
- **Fieldservice Vector Ingest Vector Ingest Fieldservice Python:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Fieldservice Vector Ingest Vector Ingest Fieldservice Python:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `src/fieldservice_ingest.py` wraps `pdf.parse` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a field service RAG ingestion example that is the entire dependency story.
