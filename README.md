# GC Estimator

**Live app:** https://humzyyy.github.io/gc-estimator/

A browser-based estimating tool for residential general contractors. You build the job cost line by line, it calculates the price with the right overhead and profit math, and it gives you a clean client proposal you can print or save as a PDF.

## Why I built it

I co-founded and run a general contracting company in New Jersey (kitchen and bath remodels, buildouts). We priced jobs in spreadsheets, and the same mistakes kept showing up:

- **Markup vs. margin confusion.** Adding 20% on cost only gives you a 16.7% margin. On a $60K kitchen that gap is about $2,400.
- **Forgotten costs.** Permits, dumpsters, protection, supervision and sales tax on materials get left out because they don't belong to any one trade.
- **Internal numbers leaking to clients.** The sheet we price from isn't the document a homeowner should see.

This tool puts our four-part pricing method into an app so every partner prices a job the same way.

## How the price is built

```
1. Direct costs        labor + materials + subs + equipment (qty × unit cost)
   + sales tax on materials
2. General conditions  permits, dumpsters, protection, supervision, cleanup
   + contingency %
   = Total job cost
3. Overhead            ┐  applied as % of selling price (margin)
4. Profit              ┘  or % added on cost (markup), and you choose which
   = Contract price
```

In **margin mode**, price = cost ÷ (1 − overhead% − profit%), so the percentages you type are the share of the final price you actually keep. The summary shows gross margin, effective markup, and whether you hit your target margin.

## Features

- Kitchen and bathroom templates (sample numbers you replace with your own pricing)
- Line items by division with Labor / Material / Sub / Equipment types and a cost-mix breakdown
- Margin vs. markup toggle with a target-margin check
- Payment schedule by milestone, with a check that it totals 100%
- **Client proposal view:** scope grouped by division, contract price, payment schedule, allowances and exclusions, and signature lines. No internal costs are shown.
- Print or save the proposal as a PDF
- Autosaves in your browser; save and open estimates as files
- One HTML file with no dependencies, no build step and no backend. Your data stays on your machine.

## Run it

Open `index.html` in any browser, or use the live link above.

## How it was made

I designed the workflow, the pricing logic, and the client-proposal format from how we actually price jobs. I built the code with Claude (Anthropic). I'm not a trained software engineer. I use AI to turn real operating problems into working tools.

## Roadmap

- Change-order log tied to the original estimate
- Estimate vs. actual job costing after the job closes
- Saved price book of unit costs by trade

## License

MIT
