# Build brief — Exit With Care engine

You are building a local toolkit for a one-person sell-side business brokerage. The operator (Danny) represents owners selling companies ($2M–$20M revenue, home services and commercial services, VA/MD/DC) to long-term buyers who agree in writing to employee-protection terms. He is the only human operator.

Constraints:
- Everything runs locally. Python 3 and SQLite. Data stored as files in this repo.
- No cloud services, no paid APIs, no external accounts.
- Ask before adding any dependency beyond the Python standard library plus `anthropic` and `pyyaml`.
- Plain language everywhere, no business jargon.
- Every generated document gets a header with the date and "DRAFT — not sent".
- Never invent a number that is not in the input. Mark anything estimated as ESTIMATE.
- Nothing is ever sent automatically. All outreach is drafts in files for Danny to approve.

## Build order — show each stage working before building the next

### 1. Buyer database (`data/`)
SQLite database `data/buyers.db`. Schema: name, firm, contact email/phone, buyer type (searcher, family office, owner-operator, competitor, ESOP), industries, states, min/max deal size, equity available, `signs_crew_terms` (yes/no/unasked), `hold_period_years`, `notes`, `last_contact_date`.
CLI `buyers.py`: add, search, and score buyers against a seller profile (industry, state, size, requires crew terms). Hard rule: a buyer with `signs_crew_terms = no` must never score as a match, no matter how well everything else fits.

### 2. Seller intake (`intake/`)
Input: a folder with an owner's financials (CSV or pasted text: 3 years revenue, expenses, owner salary, owner perks, rent, one-time items). `normalize.py` produces `sde.md`: seller's discretionary earnings with add-backs itemized, 3-year trend, red flags, and missing documents.

### 3. The book (`book/`)
`cim_template.md` with sections: business overview, services, team and key people, financial summary, facilities and lease, customers, growth notes, and "Seller's terms for the team" (the employee protections the owner wants written into the deal). `build_book.py` merges an intake folder (sde.md, an owner interview transcript .txt, a facts.yaml) into a completed draft CIM.

### 4. Outreach (`outreach/`)
Given a seller profile (industry, state, size range — NO company name, no identifying details), generate per-buyer teaser emails from `teaser_template.md`, personalized to each buyer's stated criteria. Drafts go to `outreach/drafts/` as individual .md files. Never send anything. NDA tracker `nda.py` logs buyer, date sent, date signed, status, in SQLite.

### 5. Deal tracking (`deals/`)
One folder per live deal with `status.yaml` (stage: intake, book, outreach, NDA, LOI, diligence, closing, post-closing), a diligence checklist generated from `diligence_template.md`, and `followups.md` (who owes what by when). `pipeline.py` prints a one-page pipeline summary: every deal, stage, next action, next action date.

### 6. Post-closing (`postclosing/`)
For closed deals: track the deal's written employee-protection terms (stay bonuses at 6/12 months, retention escrow release at 24 months, severance plan, name license) with milestone dates, and generate quarterly check-in email drafts to buyer and seller. Drafts only.

## Sample data and tests
Include sample data: one fictional seller, five fictional buyers (two who refuse crew terms). `run_tests.py` exercises each script against the sample data, including the hard rule in stage 1: the two refusing buyers must never match.

Build in the order above. Stop and show each stage working on the sample data before building the next.
