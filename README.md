<p align="center"><img src="patchwell.png" width="96" alt="Patchwell"></p>

<h1 align="center">Patchwell</h1>

<p align="center">Cited web research, transcription with word timestamps, and spreadsheet cleaning with a change log, for AI agents.<br>
Remote MCP server and plain HTTP API. Pay per call, no subscription.</p>

<p align="center"><a href="https://patchwell.io">patchwell.io</a> · <a href="https://patchwell.io/quickstart">Quickstart</a> · <a href="https://patchwell.io/docs">API reference</a> · <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.patchwell">MCP Registry</a></p>

<p align="center"><a href="https://glama.ai/mcp/connectors/io.patchwell/patchwell"><img src="https://glama.ai/mcp/connectors/io.patchwell/patchwell/badges/score.svg" alt="Patchwell MCP connector rated on Glama"></a></p>

---

## Tools

<!--s:storefronts.github-repo.readme-tools-->

| Tool | What it returns | Price |
|---|---|---|
| `research_web` | An answer where each sentence cites the page it came from, what the sources couldn't confirm, and a confidence grade. Topics, markets, products, companies, regulations, published research. When the answer has to be worked out from several facts (an age at an event, a difference between two years), the first sentence states it and shows the arithmetic. Send `"depth": "deep"` to search about twice as wide on hard multi-step questions, or `"private": true` to keep the question inside Modal, the cloud Patchwell runs on (same price). Declines questions about private individuals and living people's private details (home, contact details, whereabouts); history and public figures' published biographies are fine. | $0.02 per answered question, $0.06 with `"depth": "deep"`. Declined or unanswered: free |
| `transcribe_media` | Text, word-level start/end times and confidence, who said each word (Speaker 1, 2, ..., or a name when the recording says it in a set phrase like "My name is ...", with the quote as evidence), speaker turns, sentence segments, SRT and VTT with speaker tags. Audio or video URLs up to 3 hours, or up to 24 hours with `max_seconds` set that high. Stock phrases speech models invent over silence ("Thanks for watching!") and repeated loops are removed, each with a flag holding the original text and timestamps. | $0.06 per audio hour (min. $0.01 a file) |
| `clean_data` | Clean rows from a CSV, Excel or JSON file, plus a log of every changed value, a review list, detected column types, data quality before and after, a JSON Schema and a reusable recipe. Exports to CSV and Excel. | $0.01 per 1,000 rows |
| `get_job_result` | The result of a long job (anything over about 100 seconds returns a `job_id`). | Free |
| `cancel_job` | Stops a long job that is still running; its whole reservation comes back. | Free |
| `get_audio_clip` | Up to 20 seconds of a transcribed recording as MP3, so a person can hear a spot the speaker labels are unsure of. | Free (300 clips a day) |
| `submit_batch` | Runs up to 10,000 items for one tool in parallel. Track it with `get_batch`, read items with `get_batch_results`, stop it with `cancel_batch`, find old ones with `list_batches`. | Each finished item costs one call of its tool; failed items are free. The four helpers are free |

Any MCP client can list these tools without a key; running one needs a Patchwell API key. Over the HTTP API, research, transcription and cleaning can instead be paid per call with [x402](https://www.x402.org), no account: call the tool's route without a key and the 402 answer carries the terms.

<!--/s-->

<!--s:storefronts.github-repo.readme-quality-intro-->
Measured quality, regenerated from the stored benchmark results on every deploy (a score taken on code that has since changed is withdrawn until it's re-measured). Each research question has a spending limit, so it never costs more than its price.<!--/s-->

<!-- facts:quality-md -->
- **Transcription** (measured 2026-12-03): 98% of words right on clean read speech; 96% of words right on harder read speech; 91% of words right on parliament speeches; 87% of words right on earnings calls with accents; 85% of words right on crowded meetings. Measured on 5 public test sets, 1479 recordings, 171 minutes of audio, scored with the standard English text normalizer. Most misses are on overlapping speakers and phone-quality audio.
- **Research** (measured 2026-12-02): Simple factual questions (SimpleQA Verified, 300 public benchmark questions): when it answers, it's right 97% of the time (likely 94 to 98%), and it answers 97% of them; the rest come back unanswered, free; Questions that need several facts combined (FRAMES, 300 public benchmark questions): when it answers, it's right 91% of the time (likely 87 to 94%), and it answers 83% of them; the rest come back unanswered, free. Each set has 300 questions, so each figure has a range.
- **Data cleaning** (measured 2026-12-03): Finds 88% of duplicate people in files it never saw (239 real duplicate pairs); 97% of the pairs it flags are real duplicates, with 0 wrong merges on these files; Finds 84% of duplicate companies in files it never saw (282 real duplicate pairs); 97% of the pairs it flags are real duplicates, with 0 wrong merges on these files. Measured on sealed files whose writers never saw the code.
- **Speaker labels**: accuracy by kind of recording is on https://patchwell.io/trust.
<!-- /facts:quality-md -->

## Get a key

<!--s:storefronts.github-repo.readme-trial-->
Free key with $1 of credit. It needs an email but no card. You get one per email and one per network every 30 days, and only a set number go out each day:<!--/s-->

```bash
curl -X POST https://patchwell.io/v1/credits/trial \
  -H "Content-Type: application/json" -d '{"email": "you@example.com"}'
```

Or buy credit at [patchwell.io](https://patchwell.io/#pricing). Keys look like `pw_live_...`.

## Connect

**Claude (web and desktop) or ChatGPT**

<!--s:storefronts.github-repo.readme-connect-apps-->
Add a custom connector with the address `https://patchwell.io/connect/`. The app opens a Patchwell page where you paste
your key or get a free one, then sends you back.<!--/s--> In Claude it's under Customize, then Connectors, then Add. In ChatGPT, use
developer mode.

**Claude Code**

<!--s:storefronts.github-repo.readme-connect-code-->
Install the plugin, then run `/mcp`, pick `patchwell` and sign in. A Patchwell page asks for your key or gives you a
free one.<!--/s-->

```
/plugin install patchwell --marketplace aidan-mccollum/patchwell
```

Or connect with a key you already have:

```bash
claude mcp add --transport http patchwell https://patchwell.io/mcp/ --header "Authorization: Bearer YOUR_KEY"
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/aidan-mccollum/patchwell
```

Then run `/mcp auth patchwell` inside Gemini CLI to sign in.

**Cursor, Windsurf and other clients that take JSON config**

```json
{
  "mcpServers": {
    "patchwell": {
      "type": "http",
      "url": "https://patchwell.io/mcp/",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**Claude Desktop** (through the `mcp-remote` bridge)

```json
{
  "mcpServers": {
    "patchwell": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://patchwell.io/connect"]
    }
  }
}
```

<!--s:storefronts.github-repo.readme-connect-desktop-->
The first time Claude Desktop starts the bridge, a Patchwell page opens in your browser and asks for your key or gives
you a free one. The key stays out of this file.<!--/s-->

**Plain HTTP**

```bash
curl https://patchwell.io/v1/research \
  -H "Authorization: Bearer $PATCHWELL_KEY" -H "Content-Type: application/json" \
  -d '{"ask": "Which open-source licenses allow commercial use?"}'
```

## What a research answer contains

<!--s:storefronts.github-repo.readme-research-fields-->

| Field | What it holds |
|---|---|
| `answer` | The answer. Each sentence ends with the URL of the page it came from, in brackets |
| `claims` | Each fact the answer rests on, with its page (URL and title) and the quote found on that page, so your code can check it without fetching anything |
| `sources` | The pages the answer rests on, with their titles |
| `gaps` | What the sources didn't confirm, and where they disagree |
| `confidence` | `high`, `medium` or `low` |
| `billing` | What the call cost: $0.02 for an answer ($0.06 at `"depth": "deep"`), nothing when it declines or finds no sourced answer |

A worked-out claim (an age at an event, a difference between two years, who was older) carries `"derived": true`, `derived_from` (the facts it rests on) and `calc` (the arithmetic). Code re-checks that arithmetic, which may use only numbers and dates from the cited facts and your question, small counts and unit conversions.

Before you see the answer, code checks each claim against the page it cites. The quote behind a claim has to appear on that page (the match ignores case, punctuation and spacing; the quote you get back is the page's own text), and code redoes any arithmetic. Then two checks read the question, the answer and the quotes, with each quote's page title, section heading and the text around it, one plainly and one hunting for a flaw, and both must agree that the evidence answers exactly what was asked. If either says no, the engine researches again; if it still can't establish the answer, you get no answer and pay nothing. A passing claim tells you the page says it, so open the cited page before you rely on anything important.

<!--/s-->

## Also on Apify

The same tools run as Apify Actors, billed through your Apify account at Apify per-event prices, which can differ from the direct API:
[research](https://apify.com/patchwell/patchwell-research) ·
[transcribe](https://apify.com/patchwell/patchwell-transcribe) ·
[clean data](https://apify.com/patchwell/patchwell-clean-data)

## Built for automations

<!--s:storefronts.github-repo.readme-automations-->

- **Retries never charge twice:** send an `Idempotency-Key` header; a retry gets the first response back.
- **Webhooks:** add `callback_url` and get the result POSTed when it's done, signed with HMAC-SHA256 and retried for about two hours.
- **Presets:** save a configuration once (`PUT /v1/presets/<name>`) and send `"preset": "<name>"`.
- **Exports:** `POST /v1/export?format=docx` (or `srt`, `vtt`, `txt`, `md`, `csv`) turns a transcript into a file.
- **Speaker labels you can check:** every word carries `spk_p_wrong`, the chance its speaker label is wrong (checked on recordings held out from our tuning), and `speaker_review` lists the spots worth a listen with links that open the file at that second.
- **Stable results:** every result has `schema_version`; within v1, fields are only added.

- **Talk-time analytics:** each speaker's share, pace, turns, longest stretch, questions and interruptions.
- **Rename speakers** in the Claude card, or with `POST /v1/rename` and `speaker_names` on exports.
- **Templates:** n8n workflows (tested inside n8n) and a schedulable podcast-to-notes script at [patchwell.io/automations](https://patchwell.io/automations).

<!--/s-->

How these numbers were measured, and where the tools fall short: [patchwell.io/trust](https://patchwell.io/trust).

## Privacy and limits

<!--s:storefronts.github-repo.readme-privacy-->

- Patchwell deletes input files (audio, video, spreadsheets) after each call. It keeps a long job's result up to 7 days for pickup, and the full response to a request sent with an `Idempotency-Key` for 24 hours, so a retry gets the same answer.
- Research questions aren't kept unless you turn that on: the box when you buy credit, the account setting (`POST /v1/account/privacy`), or the header `X-Patchwell-Retain: on`. Kept questions stay 30 days with contact details removed, and Patchwell uses them only to find where the tool goes wrong.
- The research model, an open-weight model, runs at Sail Research, which keeps nothing after the request and never trains on it. Send `"private": true` and Sail never receives it: the model runs inside Modal, the cloud Patchwell runs on, which never trains on it and deletes it after processing. Wikipedia is usually checked before a paid web search; the search providers listed in the privacy policy receive the search queries the tool writes from your question. Search results (titles, links, snippets) are cached for 3 days under a one-way fingerprint of the query. Every provider is listed in the [privacy policy](https://patchwell.io/privacy).
- Research declines questions about private individuals and living people's private details (where they live, contact details, whereabouts, tracking someone). History is fine: people who died before 1976 or were born more than 110 years ago can be researched in full. Living public figures' public activities and what their published biography records (marriages and children named there) are fine; their relatives don't inherit that. If a key keeps sending declined questions, Patchwell pauses research on it for 24 hours.
- Speaker labels use voice embeddings computed in memory during one call and never stored. Send `"speakers": false` to skip them.
- The tools refuse URLs that point at private or internal network addresses.
- If Patchwell shuts down, you get at least 30 days' notice and a refund of all unused credit you paid for. Good-faith testing, including trying to break the refusals, is welcome: see the [terms](https://patchwell.io/terms#testing).

<!--/s-->

## About this repository

This repo holds the MCP Registry entry (`server.json`), the Claude Code plugin (`plugins/patchwell`), the Gemini CLI
extension (`gemini-extension.json`), the Cursor plugin (`.cursor-plugin/`) and these docs. The service runs at
patchwell.io.

Questions: patchwell.support@gmail.com
