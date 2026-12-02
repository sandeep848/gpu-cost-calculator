# GPU Hosting Cost Calculator — demo

A standalone HTML/CSS/vanilla JavaScript demo. Open `gpu-cost-calculator.html` directly in any modern browser; no backend, account, API key, database, build tool or runtime dependency is needed. `index.html` redirects visitors to that page. This is a separate project, with no Speech-cloning integration.

## Features

- 16 configurations: University Server, Vast.ai, RunPod, Hugging Face, Modal, Lightning AI, Lambda and custom providers.
- Adjustable hours/day, active days/month, GPU count, storage, network, subscriptions, credits and taxes.
- Editable hourly rates and VRAM, instant calculations, comparison bars, filters, source links and verification dates.
- Provider-bound compute credits, with separate one-time and monthly renewal handling.
- Approximate USD/EUR display and editable EUR-per-USD rate. All inputs remain USD.
- Responsive light/dark layouts, keyboard-accessible controls, reset and CSV export.

The default is Vast.ai RTX 4090 at an **illustrative** $0.07/h, 4 h/day, 30 days and 1 GPU: **120 GPU-hours, $8.40/month (about €7.70)**. No credits or extra costs are assumed.

## Test

Playwright is a development-only dependency for browser tests. The demo itself has no dependencies.

```sh
npm ci
npx playwright install --with-deps chromium
npm test
```

The suite covers 71 checks: default output, credit eligibility and caps, annual treatment, fees and tax, all provider/model dropdowns, persistent overrides, sliders and boundaries, interactive bars, themes, CSV download and formula escaping, USD/EUR conversion, and responsive widths of 320/375/768/1280 pixels.

To test the deployed page:

```sh
npm test -- https://sandeep848.github.io/gpu-cost-calculator/gpu-cost-calculator.html
```

An optional `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` selects an already installed Chromium binary.

## Deploy

In repository **Settings → Pages**, choose **GitHub Actions** as the source. Push to `main` or run **Test and deploy calculator demo** manually in Actions. The workflow copies only the two HTML files and `.nojekyll` into `_site`, tests that exact artifact, then uploads and deploys it. Deployment is gated on successful tests.

Verify the run succeeds, the exact URL returns HTTP 200, the served HTML matches the committed calculator and the live browser suite passes. An older version returning 200 does not prove a new revision is deployed.

## Calculation policy

GPU hours = daily hours × active days × number of GPUs. Compute = GPU hours × rate. Subtotal = compute + storage + networking + subscriptions. Credits used = min(eligible compute, available credits). Net = max(0, subtotal − credits used). Monthly = net × (1 + tax / 100).

Credits apply only to their assigned provider's GPU compute, never ancillary fees or tax. Annual projects 12 identical usage months; one-time credits are consumed once across the year, or refreshed monthly when selected. Weekly = annual / 52. Hourly and active-day costs are compute before credits and tax.

Compared rows share usage, ancillary fees and tax; credits stay with their owner. The cheapest alternative comes from another provider. University access is opt-in. Custom configurations enter comparison after an explicit rate edit. VRAM is per GPU; adding cards does not pool memory or guarantee speedups. Actual multi-GPU bundles, availability, plan restrictions and billing increments vary. Equal GPU hours do not imply equal workload throughput.

## Pricing snapshots

Official base rates checked **2 Dec 2026**. All rates can be overridden. Vast.ai values are user-supplied illustrations rather than verified offers.

| Provider | GPU | USD / GPU-hour | Source / scope |
| --- | --- | ---: | --- |
| University Server | Existing GPU | 0 | Assumption; authorized access and no direct charge |
| Vast.ai | RTX 4090 / 3090 / 5090 | 0.07 / 0.11 / 0.25 | [Marketplace](https://vast.ai/pricing); illustrative |
| RunPod | RTX A5000 / 3090 | 0.27 / 0.50 | [A5000](https://www.runpod.io/gpu-models/rtx-a5000), [3090](https://www.runpod.io/gpu-models/rtx-3090); Secure Cloud |
| Hugging Face | T4 small / L4 | 0.40 / 0.80 | [Single-GPU Spaces](https://huggingface.co/docs/hub/spaces-gpus) |
| Modal | T4 / L4 / A10 | 0.54 / 0.7416 / 0.99 | [GPU task rates](https://modal.com/pricing), per second × 3,600; CPU/RAM separate |
| Lightning AI | T4 / L4 | 0.55 / 0.79 | [Single-GPU starting rates](https://lightning.ai/pricing) |
| Lambda | A10 / A6000 | 1.29 / 1.09 | [Instance list rates](https://lambda.com/pricing) |
| Custom Provider | Configurable | User-entered | No official quote assumed |

Approximate FX snapshot: [ECB, 1 Dec 2026](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html), 1 EUR = 1.0907 USD; reciprocal rounded to 0.916843 EUR/USD. This is not a live feed or transaction quote. Conversion fees are excluded.

Review provider terms and enter additional charges yourself. To update snapshots, edit the HTML `catalog`, its `CHECKED` date and the FX default; update this README, test and redeploy.
