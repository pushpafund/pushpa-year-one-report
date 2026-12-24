# impact.pushpafund.com: notes for Claude

The public impact report site. One static `index.html` plus fonts and images, Chart.js from a CDN, no build step. Netlify site `pushpa-year` deploys `main`, so merging publishes.

## State (20 Dec 2026)
- Holds "Year One, 2024 to 2025". It still shows some retired figures and words; Mahian chose not to patch it and to redesign it as a multi-year site instead (2026 report due 31 Jan 2027).
- Until that redesign starts, don't edit this page. Report problems instead.

## Rules
- Impact or money figures must match the Notion Verified Figures page. Money comes from Supabase pushpa-finance.
- "Contribute" and "community members", never "donate" or "donors". No "empower", "beneficiaries", "charity" or saviour language. No em dashes. British English.
- Brand Guidelines v2.1. Mobile first (390px and 1440px). Anything animated needs a reduced-motion path.
- No member names or emails. Never deploy or merge your own PR.

## Oversight mode (for anyone checking rather than building)
If you have been asked to review, audit or report on this repo rather than change it (for example by Farah or another director), work like this:
- Read only. No commits, branches or PRs unless the person asks for one in that message.
- Check the live system (the deployed site, Supabase, Sanity, Stripe) before trusting this repo, its docs or any note. If they disagree, the live system wins; say so.
- Report what exists, what state it is in, what is missing and what needs a decision. Give the source and the date checked for every claim, and mark it Verified (read live), Stated or Assumed. Say plainly what you could not check.
- A wrong number is usually a data or definition problem. Trace it and report the chain; don't patch code to hide it.
- Read the Decision log before calling anything a fault: it may be deliberate.
- Never deploy, merge, write to a database, or change platform settings. If something looks urgent, stop and tell the person who owns it.
- Counts only. No member names or emails in output.
