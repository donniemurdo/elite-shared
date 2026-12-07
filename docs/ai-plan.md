# Claude AI in EliteFM and the survey apps: plan

Written 7 December 2026. Plan only, nothing built. Prices checked the same day on Anthropic's pricing page.

## 1. In short

* One company Anthropic API account, separate from Greg's own Claude account. No chat history, memory or projects from claude.ai are used or visible.
* The API key lives only in the existing Cloudflare Worker `elite-surveys`. FileMaker and the survey apps call the Worker, never Anthropic directly.
* First job: read supplier PDFs and return draft lines for a person to check. Nothing is saved or sent without a person confirming it.
* Expected cost: about £30 to £60 a month at the volumes in section 6, with a hard spend limit set in the Anthropic account.

## 2. Keeping it separate from Greg's own Claude (Greg, 2026-12-07)

| Question | Answer |
|---|---|
| Does it see Greg's chats, memory or projects? | No. The API (platform.claude.com, called the Console) is a separate product from claude.ai. Each request is stateless: Claude sees only what the Worker sends in that request. |
| Whose account? | A new Console organisation in the company name, opened with a company mailbox (not Greg's personal login), paid by company card. Greg is its admin. |
| Is our data used for training? | No. Anthropic's Commercial Terms say it may not train models on customer content. |
| Is our data kept? | For the models in this plan, prompts and replies are not kept after the reply by default. Exceptions: content flagged by Anthropic's safety systems can be kept up to 2 years; the Batch API keeps data 29 days and the Files API until deleted. This plan uses neither: PDFs are sent inline in the request. |
| Which contract? | UK customers contract with Anthropic Ireland Ltd; the Data Processing Addendum is part of the Commercial Terms. |
| Where is it processed? | Anthropic offers only "global" or "US only" processing today, no EU or UK option. Requests leave the EU (our R2 storage stays in the EU). If EU only processing becomes a must, Claude on AWS Bedrock in an EU region is the alternative (separate AWS account, about 10% dearer, availability to be checked). Recommended: global, under the DPA, and send no more personal data than the job needs. |

## 3. How it fits together

```
FileMaker Cloud  --Insert from URL-->  Worker /api/ai/*  --HTTPS-->  Anthropic API
Survey app / admin (staff login) ---->       |
                                             +--> R2: usage log (no document content)
```

* **Worker:** new routes under `/api/ai/`, one per task (`extract`, `draft`, later others). Each task has a fixed instruction text and a fixed output shape (structured outputs, JSON), so FileMaker always gets the same fields back.
* **FileMaker:** a script sends the PDF (Base64Encode of the container) and the task name, gets JSON back, and fills draft lines on a review card. The person ticks Apply or Discard.
* **Survey apps:** use AI only when online. Offline first stays: no AI step ever blocks a save, measure or fit.
* **Checks in the Worker, not trusting the AI:** sum of extracted lines against the document total, quantities and prices are numbers, cm stays cm. Anything that fails is flagged on the line.

## 4. Security

* **API key:** Worker secret `ANTHROPIC_API_KEY`. Greg adds it himself in the Cloudflare dashboard (Workers, elite-surveys, Settings, Variables and Secrets) or with `npx wrangler secret put ANTHROPIC_API_KEY`. Never pasted into chat, notes or commits.
* **Staff:** survey app and admin already sit behind Microsoft login (Cloudflare Access). AI routes reuse it; office and admin only to start.
* **FileMaker:** a Cloudflare Access service token named FileMaker, with a Service Auth policy limited to `/api/fm/*` and `/api/ai/*` (the same token planned in [survey-to-filemaker.md](survey-to-filemaker.md)). The Worker today accepts only tokens with an email, so it needs a small change to accept this service token by its Client ID on those paths only. Client ID and Secret are kept in a FileMaker settings field that only Full Access can see.
* **Cost guard:** monthly spend limit in the Console, plus a daily request cap per user in the Worker.
* **Log:** each call logs date, user, task, model, tokens and cost to R2 (`ai/log/YYYY-MM.jsonl`). No document content in logs.

## 5. Model and prices (Anthropic, checked 2026-12-07, USD per million tokens)

| Model | Input | Output | Use |
|---|---|---|---|
| Claude Opus 5.5 | $4 | $20 | Recommended for all tasks to start: most accurate on PDFs and tables |
| Claude Sonnet 5.5 | $2 | $10 | Option if volume grows; about half the cost |
| Claude Haiku 5.5 | $0.10 | $0.50 | Option for small, simple tasks (tidying notes) |

The model is one Worker setting per task, so it can change later without touching FileMaker. Recommendation: start on Opus 5.5, measure accuracy on real documents, then decide per task whether a cheaper model holds up.

## 6. Estimated monthly cost

Rough sizes: a 4 page supplier PDF is about 14,000 input tokens and 3,000 output tokens.

| Task | Per month (guess) | Cost each, Opus 5.5 | Month |
|---|---|---|---|
| Supplier PDFs read | 150 | about 10p | £15 |
| Large acknowledgements checked (about 30 pages) | 40 | about 40p | £16 |
| Customer email to draft quote | 100 | about 6p | £6 |
| Chasing email drafts | 200 | about 2p | £5 |
| Survey note tidy and checks | 100 | about 2p | £2 |
| **Total** | | | **about £44** |

Half that on Sonnet 5.5. Cloudflare cost stays inside the current plan. Billing is prepaid credit in USD (minimum $5); suggested start: $50 credit, $75 monthly limit, auto reload off.

## 7. Uses, in priority order

1. **Supplier PDFs into draft lines.** Curtainwise quote and fabric metres PDFs first (matched by Q- number and Location), then other suppliers' quotes. Note: if Curtainwise can send its CSV or Excel export (open decision 1 in HANDOVER section 11), that import needs no AI and is more reliable; AI then covers the suppliers who only send PDFs.
2. **Large supplier acknowledgements checked** (Greg, 2026-12-07). The acknowledgement PDF is compared line by line with what we ordered and a difference list comes back: missing or extra lines, quantity, price, product or fabric code, colour, size, delivery date, carriage. Matching lines are just counted; only differences are listed, each with its page number so the office can check it in the PDF. Until the Purchasing section exists, the comparison is against the supplier's lines on the quote (or sales order); once POs exist, against the PO. Size: one request takes up to 600 pages or 32 MB; anything bigger is split by the Worker into parts and the results joined. A 30 page acknowledgement costs about 40p on Opus 5.5. The Worker does the arithmetic checks itself (line totals, document total) rather than trusting the AI.
3. **Supplier price lists** (PDF or Excel) into proposed cost changes, shown as old against new for a person to accept.
4. **Customer email to draft quote:** paste an enquiry, get draft lines from saved products and past quotes.
5. **Chasing drafts** for quotes, overdue POs and unpaid proformas from the needs attention lists. Drafts only; a person sends.
6. **Survey app:** tidy measurer notes, flag measurements that look wrong. Online only.
7. **Ask the data** ("what's due for Meallmore this month"). Last: needs the most data sent out and the most care.

Each step stays inside the EliteFM roadmap phase gates; nothing is built ahead of them without Greg's OK.

## 8. What Greg sets up

1. Open a Console account at platform.claude.com with a company mailbox (for example an accounts or IT address), organisation name Elite Contract Furniture. Do not sign in with the personal Claude login.
2. Add billing (company card), buy $50 credit, set a $75 monthly spend limit, auto reload off.
3. Create a workspace "Elite apps" and one API key in it named `elite-surveys-worker`.
4. Put the key straight into the Worker secret (section 4). Tell the thread it is done; never send the key.
5. Collect 10 recent supplier PDFs for testing (5 Curtainwise, 5 others) and 5 large acknowledgements with their quotes or orders, with the correct answers known.

## 9. Build steps (after Greg's go ahead)

| Step | What | Where | Live risk |
|---|---|---|---|
| 1 | Access service token and policy (Claude, only when Greg asks) | Cloudflare | None to the survey app |
| 2 | Worker: `/api/ai/extract`, service token check, usage log, caps, tests with a fake Anthropic reply | elite-softfurnishing-survey | Low: new routes only, existing routes untouched |
| 3 | Test on the 10 PDFs and 5 acknowledgements: accuracy per field and real cost per document, written up for Greg | cloud | None |
| 4 | FileMaker: "Read supplier PDF" script and review card on the quote (local files via ADK, in turn with other threads) | EliteFM | None until uploaded |
| 5 | Go live, review cost and accuracy after one month, then pick the next use from section 7 | | |

## 10. Decisions for Greg

1. Processing region: global under the DPA (recommended) or EU only via AWS Bedrock.
2. Model: start every task on Opus 5.5 (recommended), or Sonnet 5.5 from the start to halve cost.
3. Who may use AI features at first: office and admin only (recommended), or measurers too.

## Sources

* [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing)
* [API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
* [Data residency](https://platform.claude.com/docs/en/manage-claude/data-residency)
* [Commercial Terms](https://www.anthropic.com/legal/commercial-terms)
