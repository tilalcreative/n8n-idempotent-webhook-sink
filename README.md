# n8n workflows: idempotent webhook sink, feed de-dupe/ranker, daily digest

Three importable n8n workflows, plus the offline harnesses used to measure them. Every number below comes from an actual run.

## Workflows

**1. Idempotent webhook sink (5 nodes).** De-dupe plus retry before the sheet/CRM write. Measured on a 1,000-event stream with 10% duplicate deliveries and a 5% downstream failure rate: a naive sink wrote 89 duplicate rows and lost 51 events; this one wrote 0 duplicates and lost 0.

The lost events are the part people underestimate. Duplicates are visible and annoying; losses are invisible and corrupt reporting. Retrying with the same key fixes both, because a retried write that already succeeded is a no-op.

**2. Lead Radar (12 nodes).** A jobs feed that repeats the same postings daily, ranked and de-duplicated into one digest. Measured: 13 live topics scanned, 6 ranked and shown, first run 8.37 s, second run 0.99 s with 0 new rows. The second run being cheap is the point: the de-dupe layer means you only pay for what is new.

**3. Daily feed digest (7 nodes).** One email, only what changed.

## Contents

- workflow JSON files (import via n8n → Workflows → Import from File)
- `lead_radar.py`, `sink.js` — run the logic without an n8n instance
- `README.md` — import steps and node notes
- `LICENSE.txt` — buyer licence: your own projects and client work, no resale

## Verify without n8n

```bash
python3 lead_radar.py    # ranking + de-dupe
node sink.js             # idempotent sink simulation
```

## Design notes

- Put the de-dupe before the write, not after. Cleaning duplicates later costs a query per run, forever.
- Keep a deterministic key. Timestamps and random ids are not keys; `source + external_id + event_type` is.

## Full pack

The three workflow files, the harnesses, and the licence are packaged here: https://tilalcreative.gumroad.com/l/hagdez

Numbers and notes are from my own runs; no client data, no invented figures.
