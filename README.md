# Exit With Care — Engine

The delivery toolkit for Exit With Care, a one-person sell-side business brokerage. Danny Gleason represents owners selling companies ($2M–$20M revenue, home services and commercial services, VA/MD/DC) to long-term buyers who agree in writing to employee-protection terms.

Everything here runs locally. Python 3 + SQLite, data stored as files in this repo. No cloud services, no paid APIs.

## How a deal flows through the toolkit

1. **Buyers first** (`data/`) — the buyer database is the core asset. Every buyer is scored against a seller, and a buyer who won't sign crew-protection terms never matches.
2. **Intake** (`intake/`) — an owner's financials go in, a normalized SDE summary comes out.
3. **The book** (`book/`) — the CIM is drafted from the intake output, the owner interview, and a facts file.
4. **Outreach** (`outreach/`) — teaser drafts per matched buyer (never any company name before an NDA), plus the NDA tracker.
5. **Deals** (`deals/`) — one folder per live deal: stage, diligence checklist, who owes what.
6. **Post-closing** (`postclosing/`) — tracks the written employee-protection terms and their milestone dates after a sale closes.

## Rules that never bend

- Drafts only. Nothing is ever sent automatically. Danny approves every word that leaves.
- Confidentiality is absolute: no seller's name or identifying details reach a buyer before a signed NDA.
- A buyer who refuses crew-protection terms is never matched to a seller.
- Never invent a number. Anything estimated is marked ESTIMATE.
- Plain language. No business jargon.

## Building it

The build brief lives in `CLAUDE.md`. Open this repo in Claude Code and tell it to follow CLAUDE.md — it builds stage by stage, showing each stage working before starting the next.
