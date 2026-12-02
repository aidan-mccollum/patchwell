# Patchwell plugin

Connects your coding agent to Patchwell's hosted MCP server. No local code, scripts or hooks: the plugin is one MCP
server entry.

## Tools

<!--s:storefronts.github-repo.plugin-tools-->

- `research_web`: answers a question from the web with a cited page for each sentence and a list of what the sources
  couldn't confirm. It won't look up private people.
- `transcribe_media`: audio or video URL to text with word timestamps, speaker labels, SRT and VTT.
- `clean_data`: CSV, Excel or JSON to clean rows plus a log of every changed value.
- `get_job_result`: fetches the result of a long job by its `job_id`.
- `get_audio_clip`: plays a moment of a transcribed recording inside the result card. Hosts that support cards keep it
  out of the model's tool list.

<!--/s-->

## Network and credentials

- The plugin talks to one endpoint: `https://patchwell.io/connect/` (MCP over streamable HTTP).
- <!--s:storefronts.github-repo.plugin-signin-->Sign-in uses OAuth 2.1 with dynamic client registration and PKCE. The first time, run `/mcp` and pick `patchwell`.
  A page on patchwell.io asks for your Patchwell key or gives you a free one with $1 of credit (one email, no card).
  Your client stores the key as its access token.<!--/s-->

## Cost

<!--s:storefronts.github-repo.plugin-cost-->
Each call spends prepaid Patchwell credit: $0.02 per answered research question ($0.06 with `"depth": "deep"`;
declined or unanswered ones are free), $0.06 per audio hour (minimum $0.01 a file), $0.01 per 1,000 rows. Listing the
tools is free.<!--/s-->

[Privacy](https://patchwell.io/privacy) · [Terms](https://patchwell.io/terms) · [Docs](https://patchwell.io/quickstart)
