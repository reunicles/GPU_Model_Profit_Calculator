# Public GPU price scan — negative results & ambiguities (2026-10-22)

Companion to `public_gpu_prices.csv`. Rows below were checked but excluded from the CSV
because no public numeric rate exists.

## Negative results (no public rate)

| Provider | GPU | page | note |
|---|---|---|---|
| CoreWeave | gb300 | https://www.coreweave.com/pricing | line-up lists GB300 NVL72; on-demand/reserved are sales-quoted only. Reserved discounts "up to 60%" negotiable. |
| Together AI | gb200, gb300 | https://www.together.ai/gpu-clusters | 512–1,000+ GPU clusters, quote-only |
| Nebius | gb300 | https://nebius.com/newsroom (AI Cloud 3.1) | GB300 NVL72 rack + single-GPU, quote-only |
| Crusoe | gb300 | https://www.crusoe.ai/cloud/pricing | in line-up, quote-only |
| GMI Cloud | gb300 | https://www.gmicloud.ai/en/pricing | pre-order only, no rate |
| Azure | b300 (ND128isr GB300 v6) | https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nd-gb300-v6-series | quote-only |
| GCP | b300/gb300 (A5) | https://cloud.google.com/blog/products/compute (A5) | reservation/Spot/Flex-start only; no list rate |
| Vast.ai | b300 | https://vast.ai/pricing/gpu/B300 | "No current offers" on 2026-10-22 — supply dried up |
| Voltage Park (Lightning AI) | b300 | via https://www.spheron.network/blog/voltage-park-is-now-lightning-ai-gpu-pricing-2026 | contracts-only |
| FluidStack | b300 | https://getdeploying.com/fluidstack-vs-gpuaas | no public price list |
| DataCrunch | — | https://www.datacrunch.io/pricing | 301 → verda.com/pricing (rebrand/merger); priced under Verda |

## Upfront-kind judgement calls

- **AWS Capacity Blocks (b300/b200/gb200/h200) & GCP A4 future-reservation** — the agent's raw
  tag was `fee`; reclassified to `prepayment` per v2 semantics: the entire reservation amount is
  charged up front and **no hourly charge applies afterwards** → the upfront IS the contract value
  (Mode B), not an extra on top of hourly (Mode A). eff_cost_ph = listed_rate.
- **Together AI reserved** — billing docs describe pre-paid credits consumed by the reserved
  cluster → `prepayment`. eff_cost_ph = listed_rate.
- **Hyperstack** — prepaid account-credit model for on-demand → `prepayment`; its reserved
  tiers are monthly-invoiced commitment discounts → `none`.
- **No `fee` rows exist** in the current public scan (no AWS-RI-style "upfront + still hourly"
  structure found among published rates).
