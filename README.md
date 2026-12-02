# SSHOMP curator
 
A single-page tool for filling gaps in the recommended metadata of SSH Open Marketplace items. It takes the lowest-scoring items from the weekly [sshompitor](https://github.com/SSHOC/sshompitor) metadata check, proposes values for the empty fields, lets a curator review them, and writes the accepted values back to the Marketplace through its API.
 
It is one HTML file, `sshomp-curator.html`, with no build step and no server.
 
## Contents
 
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Setup](#setup)
- [Working through a batch](#working-through-a-batch)
- [Test mode and writing](#test-mode-and-writing)
- [Suggestion sources](#suggestion-sources)
- [Chat AI (GWDG)](#chat-ai-gwdg)
- [What gets written](#what-gets-written)
- [Metadata profile](#metadata-profile)
- [Data and privacy](#data-and-privacy)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
## Quick start
 
1. Download `sshomp-curator.html` and open it in a desktop browser (Chrome, Edge, Firefox) by double-clicking it.
2. Pick **Stage** in the top bar. **Test mode** is on whenever the page opens.
3. **Step 2:** click **Load latest scores**.
4. **Step 3:** paste your SAIA (GWDG Chat AI) API key.
5. Click **Fetch & suggest**, open a few rows and check the proposals.
6. Click **Review & test**, then **Run test**. Nothing is written.
7. When the test looks right, paste a Marketplace token in step 1, turn test mode off and write.
Always try a new batch type on Stage, in test mode, before writing to Production.
 
You can also serve the file locally (`python -m http.server`) and open `http://localhost:8000/sshomp-curator.html`.
 
## How it works
 
```
sshompitor snapshot (GitHub)        Marketplace API (Prod or Stage)
  scores + missing fields  ──rank──▶  live item records
                                        │
             GitHub · Crossref/DataCite · vocabulary text match · Chat AI
                                        │
                              proposals per missing field
                                        │
                           curator review (tick / edit)
                                        │
             re-read item ─▶ add still-missing values ─▶ PUT (or simulate)
```
 
- **Ranking** comes from the sshompitor snapshot file (`data/processed/full_items_MDcheck_<timestamp>.json`).
- **Item data** is always fetched live from the selected environment, and each item is re-scored with the same profile sshompitor uses (see [Metadata profile](#metadata-profile)).
- **Proposals** are made only for fields that are empty in the live record.
## Setup
 
### Step 1: Marketplace token
 
The token is needed only for writing. You can supply it in two ways:
 
- **Bearer token:** paste the token shown on your Marketplace account page. With or without the `Bearer ` prefix works.
- **Username and password:** fetches a token via `/api/auth/sign-in`. This works only for local accounts; accounts that log in through an identity provider need a copied token.
**Verify token** calls `/api/auth/me` and shows your user and role. Edits from accounts that are not moderators may need approval before they go live.
 
The token lives in memory only. It is cleared when you switch environment or reload the page.
 
### Step 2: sshompitor scores
 
- **Load latest scores** lists `data/processed` in the given repository (default `SSHOC/sshompitor`) and downloads the newest `full_items_MDcheck_*.json`.
- If GitHub is unreachable or rate-limited, download that file yourself and open it with the file picker.
### Step 3: Suggestion sources
 
| Option | Purpose |
|---|---|
| GitHub | Licence, topics, homepage, latest release for items that link a GitHub repository |
| Crossref / DataCite | Bibliographic data for items with a DOI |
| Vocabulary text match | Vocabulary terms that appear literally in the label or description |
| GWDG Chat AI | Model-based proposals for the categorisation fields; needs a SAIA key |
| GitHub token | Optional; raises GitHub's limit from 60 to 5,000 requests per hour |
 
## Working through a batch
 
### Choosing items
 
| Control | What it does |
|---|---|
| Item category | Tool, training material, publication, dataset, workflow, or all |
| Rank by | Overall score (lowest first), or the number of gaps in one field group (categorisation, access, technical, bibliographic, context, generic) |
| Only items missing | Restrict to items missing one specific field, e.g. `license`; counts are from the snapshot |
| Source | Restrict to items from one ingest source |
| Skip items already written here | Hide items this browser has already written to in this environment |
 
Batches hold 100 items. Items you write stay visible until you move to another batch. After that they drop out of the ranking, so **Next** always continues with unprocessed items.
 
### Fetch & suggest
 
This fetches the batch's live records (6 in parallel) and runs the rule-based sources, then sends the items to Chat AI in groups. Progress, status per row and the remaining Chat AI quota are shown as it runs. **Stop** finishes the requests in flight and halts.
 
### Reviewing a row
 
Click a row to open it. The left side shows the description, links to the Marketplace page and its edit form, and the missing fields:
 
- **Solid chips:** fields the tool can propose values for.
- **Dashed chips:** fields that need a person, such as contributors, media, thumbnail and related items.
The right side lists the proposals:
 
- **Field and value.** Free-text values (version, year, publisher, …) can be edited in place.
- **Source tags.** A value found by several sources shows all of them.
- **Confidence:**
  - *high*: stated in a registry or the text.
  - *medium*: strongly implied.
  - *low*: weak evidence.
- **Reason:** a short note on where the value came from.
What starts ticked:
 
| Proposal | Ticked by default |
|---|---|
| High or medium confidence | Yes |
| Low confidence | No |
| New keyword (not yet in `sshoc-keyword`) | No |
| Second value for a single-valued field (TRL, year, publisher, …) | No; ticking one unticks the other |
 
**Show payload** shows exactly what would be added to the item record.
 
## Test mode and writing
 
### Test mode
 
The **Test mode** switch in the top bar is on every time the page opens. While it is on:
 
- No request that changes data is sent to the Marketplace. Every PUT and POST except sign-in is answered inside the page and logged as `TEST`. This guard sits at the single function that talks to the Marketplace, so no code path can bypass it.
- Everything else runs exactly as in a real write: each item is re-read, the payload is built, already-filled fields are skipped, and the status shows the change count and the score the item would reach (e.g. `Test: would write 4 · 11 → 33`).
- Nothing changes locally. Proposals are not marked as written and items are not hidden, so you can rerun the test or write the same selection for real.
- No token is needed.
The top bar turns dark grey and striped, and the buttons read **Review & test** and **Run test**.
 
### Writing for real
 
1. Verify a token for the environment.
2. Turn test mode off.
3. Click **Review & write**, then **Write…**.
4. A confirmation box names the environment, host, account and number of changes. Click **Write to Production/Stage**.
Items are written one at a time. Each row shows the result (`Written · 11 → 33`, or an error with the API's message). The **Session log** records every write with its HTTP status and can be copied.
 
### Environments
 
| | API | Frontend |
|---|---|---|
| Production | `https://marketplace-api.sshopencloud.eu` | `https://marketplace.sshopencloud.eu` |
| Stage | `https://sshoc-marketplace-api-stage.acdh-dev.oeaw.ac.at` | `https://sshoc-marketplace-stage.acdh-dev.oeaw.ac.at` |
 
The coloured bar under the header always names the environment being read and written: orange for Production, blue for Stage.
 
Switching environment clears the token, the fetched items and their proposals. On Stage the ranking still comes from the production snapshot; items that don't exist on Stage show **Not on stage** and are skipped.
 
## Suggestion sources
 
### GitHub
 
Used when `accessibleAt` or a GitHub external ID points to `github.com/<owner>/<repo>`.
 
| Field | Source | Confidence |
|---|---|---|
| externalIds (GitHub) | the repository path | high |
| license | repository licence (SPDX), if it exists in the `software-license` vocabulary | high |
| keyword | repository topics that match existing `sshoc-keyword` concepts | medium |
| see-also | repository homepage, if not already in `accessibleAt` | medium |
| version (tools) | tag of the latest release | medium |
 
### Crossref and DataCite
 
Used when a DOI is found in `externalIds`, `accessibleAt` or the description. Crossref is tried first; DataCite is the fallback for dataset DOIs.
 
| Field | Source |
|---|---|
| externalIds (doi) | the DOI |
| publisher, year | Crossref or DataCite |
| journal / conference, volume, issue, pages | Crossref |
| publication-type | Crossref type mapped to the `publication-type` vocabulary |
 
All of these have high confidence and are proposed only where the field is part of the item's profile.
 
### Vocabulary text match
 
Finds TaDiRAH activity labels and existing keyword labels that occur as whole words in the label or description. Short and generic terms are excluded. All matches are low confidence, so they start unticked.
 
### Chat AI
 
See the next section.
 
## Chat AI (GWDG)
 
The tool calls GWDG's SAIA API, which is OpenAI-compatible (`POST {endpoint}/chat/completions`, `Authorization: Bearer <key>`). The endpoint defaults to `https://chat-ai.academiccloud.de/v1`.
 
### Fields it proposes
 
activity, keyword, discipline, language, intended-audience, resource-category, technology-readiness-level (tools only), license, publication-type.
 
### How answers are checked
 
The model is given the allowed codes of the closed vocabularies, loaded live from the selected environment: TaDiRAH 2, ÖFOS discipline (top levels), audience, EOSC resource category, EOSC TRL and publication type.
 
Every value it returns is then checked:
 
- **Closed vocabularies:** codes not in the vocabulary are dropped. The count of dropped values is shown on the item.
- **Language:** each ISO 639-3 code is checked against the Marketplace's `iso-639-3` vocabulary.
- **Keywords:** matched to existing `sshoc-keyword` concepts first. Unmatched ones become *new keyword* proposals with low confidence, unticked.
- **License:** must match the `software-license` vocabulary.
### Model choice
 
**Check key & models** (also run automatically when you paste a key) lists the chat models your key can use. Embedding, vision, coding and medical models are hidden.
 
The default is `mistral-large-3-675b-instruct-2512`, chosen because:
 
- it is a large instruct model that answers directly, with no separate thinking step;
- it follows code lists and JSON instructions well;
- it handles the many European languages found in Marketplace descriptions.
If your key doesn't offer it, the first available model is used, in this order:
 
`qwen3.5-397b-a17b` → `qwen3-235b-a22b` → `openai-gpt-oss-120b` → `qwen3-30b-a3b-instruct-2507` → `llama-3.3-70b-instruct` → `meta-llama-3.1-8b-instruct`
 
You can type any model name; the tool warns if it isn't in your key's list.
 
GWDG's model list changes over time. Its documentation, last updated 23 Nov 2026, no longer lists Mistral Large 3. Because the tool goes by what your key actually returns, it falls back automatically when a model disappears.
 
### Request settings
 
- `temperature` 0.2, for consistent tagging.
- `response_format: {"type":"json_object"}`. If the endpoint or model rejects it, the tool retries without it and remembers that for the session.
- For the hybrid Qwen3 models (`qwen3-235b-a22b`, `qwen3-32b`), `/no_think` is appended to skip the thinking pass.
- `<think>…</think>` blocks and code fences are stripped from answers before parsing.
### Quota and rate limits
 
**Items per request** (default 5, range 1–10) groups several items into one request. A 100-item batch then costs 20 requests instead of 100. GWDG's documentation shows example limits of 10 requests per minute, 200 per hour and 400 per day; your own limits may differ.
 
The tool reads the `x-ratelimit-*` headers on every reply and shows the requests left under the key field. It behaves as follows:
 
| Situation | What happens |
|---|---|
| Short-term window (10 s or minute) used up | Waits until it resets |
| HTTP 429 | Waits for `retry-after`, then retries (up to 6 attempts) |
| Hourly or daily quota used up | Stops asking Chat AI for the rest of the batch; other sources' proposals stay, and the message says roughly when the quota resets |
 
## What gets written
 
For each item with ticked proposals, in this order:
 
1. The item is **re-read** from the API, so edits made since the batch was fetched are respected.
2. **New keywords**, if any are ticked, are created first with `POST /api/vocabularies/sshoc-keyword/concepts` (`{code, label}`). If that fails, the keyword is skipped and noted on the item.
3. Values are **added** to the fresh record:
   - concept properties as `{type:{code}, concept:{code, vocabulary:{code}}}`;
   - plain properties as `{type:{code}, value}`;
   - external IDs as `{identifierService:{code}, identifier}`;
   - a tool's version goes into the top-level `version` field.
4. Values are **skipped** when they are already present, when a single-valued field is already filled, or when a year isn't four digits.
5. The whole record goes back with `PUT /api/{tools-services|training-materials|publications|datasets|workflows}/{persistentId}`. This is the same full-record update the curation-toolkit uses. The Marketplace stores it as a new version.
Existing values are never removed or changed; the tool only adds.
 
## Metadata profile
 
The tool scores items with the same profile as sshompitor's `validate_metadata`. The score is the percentage of these fields that are filled.
 
| Group | Tool | Training material | Publication | Dataset | Workflow |
|---|---|---|---|---|---|
| Generic | label, description, contributors, accessibleAt, externalIds, media, thumbnail, relatedItems | same | same | same | same, without accessibleAt |
| Categorisation | activity, keyword, discipline, language, intended-audience, resource-category | same as tool | activity, keyword, discipline, language, resource-category | same as publication | as publication, plus standard |
| Context | see-also | see-also | see-also | see-also | see-also |
| Access | license | license | license | license | license |
| Technical | technology-readiness-level, version | – | – | – | – |
| Bibliographic | – | – | publication-type, publisher, publication-place, year, journal, conference, volume, issue, pages | publisher, year | – |
 
## Data and privacy
 
| Data | Where it goes | Stored |
|---|---|---|
| Marketplace token | Selected Marketplace API only | In memory; cleared on environment switch or reload |
| SAIA API key | GWDG Chat AI endpoint only | In memory; in the browser's localStorage only if you tick *Remember key* |
| GitHub token | api.github.com only | In memory |
| Item label, description, URLs, existing properties | GWDG Chat AI, when that source is on | Not stored by the tool |
| DOIs, repository paths | Crossref, DataCite, GitHub | Not stored |
| Endpoint, model, items per request, IDs of written items | — | localStorage |
 
GWDG's self-hosted models don't store prompts. If you pick one of the external models offered through Chat AI (OpenAI or Anthropic), item texts are relayed to that provider.
 
## Known limitations
 
- **Stage uses Production's ranking.** sshompitor only scores Production, so on Stage some items are missing and scores may differ from the live ones.
- **GitHub rate limit.** Without a token GitHub allows 60 requests per hour, enough for roughly 30 items with linked repositories. The tool stops calling GitHub when the limit is hit and says so.
- **"Written" is per browser.** The record of written items is kept per browser and environment, not shared with other curators.
- **Out of scope.** Fields that need judgement or uploads are not proposed: contributors, media, thumbnail, related items, standard, publication-place. Use the row's *Edit form* link for those.
## Troubleshooting
 
| Symptom | Likely cause and fix |
|---|---|
| "Could not list …/data/processed" | GitHub API unreachable or rate-limited. Download the newest `full_items_MDcheck_*.json` and open it with the file picker. |
| Nothing loads at all | Some browsers restrict pages opened from disk. Serve the folder with `python -m http.server` and open it via `http://localhost:8000`. |
| "Chat AI rejected the API key" | Wrong key, or key not enabled for the API. Check it in the KISSKI/SAIA portal. |
| Model "not in this key's model list" | The model was removed or isn't enabled for your key. Pick one from the suggestions. |
| "Chat AI hour/day quota used up" | Wait for the reset shown, raise *Items per request*, or untick Chat AI and work with the other sources. |
| Many "values not in the vocabulary, dropped" | The model is inventing codes. Try a larger model, or fewer items per request. |
| "Token rejected by Production/Stage" | The token belongs to the other environment or has expired. Copy a fresh one. |
| "Write failed 400" | The API refused the record. The row note and the session log show the API's message. Check the payload with *Show payload*. |
| "Not on stage" | The item exists only on Production. |
 
