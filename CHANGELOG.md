# Changelog

All notable changes to the neels-plugins marketplace will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.66.0] - 2026-12-22

Three plugins move to AGPL-3.0, and the dated facts in all four are re-read at their sources.

- License: Digital Marketing Pro, ContentForge and SocialForge move from MIT to AGPL-3.0 (`AGPL-3.0-only`), and so does the combined Hermes bundle. Versions released before today stay available under MIT. CutForge and this marketplace repo stay MIT.
- Digital Marketing Pro 3.48.0: the model list and OpenAI's deprecations record, the dates of Google's December 2026 core and spam updates, the EU AI Act Article 50(2) deadline that passed on 2 December, and Google and TikTok ad products.
- ContentForge 4.9.0, SocialForge 1.34.0 and CutForge 1.1.5: the same model list; SocialForge also re-reads Google's deprecations record.
- A test in each of the three AGPL plugins keeps the LICENSE file, the manifests and the pages on one license.
- Hermes bundle rebuilt from the pinned commits.
- Suite total 3,579 (DMP 1303 + CF 1099 + SF 924 + CutForge 187 + marketplace 66).

## [3.65.0] - 2026-12-02

Output-quality evals for all three plugins, and the fixes their first runs found.

- Digital Marketing Pro 3.47.0:
  - An output-quality eval sends four client requests (an SEO audit, a content brief, an AI-visibility report and a campaign plan) for a fictional brand and scores what the plugin writes. The 3.46.0 baseline passed 65 of 66 checks.
  - The goldfish review passes figures a plan works out from the brief (80 false flags on a real ₹6,00,000 plan, now none) and still catches invented ones; a figure repeated from the document must match it exactly.
  - Content briefs measure the title tag and meta description (`tech-seo-auditor.py --title/--description`) and name what a visual needs, not a model.
  - SEO runs save in `~/.claude-marketing/brands/{brand}/seo/`, because Claude Code protects `~/.claude/`; runs saved earlier are still read.
- SocialForge 1.33.0: a post missing a required disclaimer is blocked; every skill saves in `~/socialforge-workspace/`, and `status_manager.py --action adopt-legacy` copies what the old folder holds; `adapt_copy.py --save` writes copy files in one layout; an output eval scores a month of posts (the 1.32.0 baseline passed 241 of 241 checks).
- ContentForge 4.8.0: `text-metrics.py --compare-to` runs the humanizer's keyword and structure check in code; the humanizer's instructions push less hard, kept after a before/after eval showed no loss; `run-audit.py` checks the humanizer's review sheet and pattern-hits file.
- CutForge 1.1.4 unchanged.
- Hermes bundle rebuilt from the pinned commits.
- Suite total 3,570 (DMP 1300 + CF 1096 + SF 921 + CutForge 187 + marketplace 66).

## [3.64.0] - 2026-12-02

Fewer keys needed.

- Digital Marketing Pro 3.46.0:
  - The AI-visibility check needs no Anthropic or OpenAI key. With `--route auto` each engine goes through the first route with keys set: DataForSEO, SearchApi, OpenRouter, Perplexity, then the vendors' own APIs. Keys travel only in headers; a URL that would carry one is refused, so SerpApi is offered as an MCP connector only.
  - Each row records its route, model, and whether the answer came from a live web search. `--max-calls` (default 30) counts the plan before anything is sent; the report links pricing pages instead of quoting prices.
  - `--mode score --answers FILE` scores answers an AI-visibility connector gathered with the same code as live runs.
  - Connector catalog 37 to 44: Profound, Peec AI, Otterly.AI, Scrunch AI, SearchApi, SerpApi, DataForSEO hosted.
  - `model_router.py` gains an OpenRouter adapter; `model_hints.json` gains dated `route_models` families for routes whose model lists carry no dates.
- SocialForge 1.32.0: `index_assets.py --vision session` and `--import-analysis` let Claude read the brand photos in the session with no Google key; each asset records the model that read it. Its router copy matches DMP 3.46.0. Claude Code's `userConfig` key store was considered and not adopted: its values reach hooks and connector servers, not the commands a skill runs.
- ContentForge 4.7.3 and CutForge 1.1.4 unchanged.
- README: how to keep a plugin on only in the folders that need it (`claude plugin disable ... --scope user`, then `claude plugin enable ... --scope local` per folder). The same note is in each plugin's README.
- Hermes bundle rebuilt from the pinned commits.
- Suite total 3,361 (DMP 1191 + CF 1066 + SF 851 + CutForge 187 + marketplace 66).

## [3.63.0] - 2026-12-02

The open items from the capability review, finished.

- Digital Marketing Pro 3.45.0:
  - The EU Code of Practice guide says what Claude already marks: an invisible text watermark on the API, the apps, Claude Code, Cowork and the major clouds, which is not a C2PA manifest, which no public tool can check, and which does not replace the brand's own disclosure.
  - Six skills keep `engagement-part` and `view-preference` under `metadata`, since claude.ai's skill upload and the Skills API refuse unknown top-level keys.
  - Agents set no thinking effort of their own, so they run at the level of the skill that called them; `memory-manager` is fixed at low.
  - Six skill descriptions reworded after a routing run found Claude answering those requests in chat (translation 0/5 to 4/5 passing runs); one eval case that named HTML it did not carry now carries it.
  - The Managed Agents roadmap describes Anthropic's hosted agents as they are now.
- ContentForge 4.7.3: `contentforge` and `cf-publish` were over the 500-line skill body; their load-when-needed parts moved word for word into each skill's `references/` folder.
- SocialForge 1.31.3: background removal without rembg no longer uses Pillow's `getdata()`, which Pillow 14 removes.
- CutForge 1.1.4 unchanged.
- `tests/test_hermes_admission.py` extracts the plugin archives with Python's `data` filter where Python has it (Python 3.14 makes it the default and refuses links and paths outside the folder).
- Hermes bundle rebuilt from the pinned commits.
- Suite total 3,278 (DMP 1120 + CF 1066 + SF 839 + CutForge 187 + marketplace 66).

## [3.62.0] - 2026-12-01

Today's models and hosts, checked against each plugin: a capability review's seven fixes.

- Digital Marketing Pro 3.44.0:
  - The AI-visibility check reads today's Claude models: on Claude 5 a reply can open with a thinking block, so it logged error rows or cut-off answers; it now reads every text block, and the ChatGPT leg sends `max_completion_tokens`. New, opt-in: `--web-search` asks Claude with its web search on.
  - The live-write gate blocks the step when it cannot run (Claude Code 2.1.295+, `onFailure: "block"`). Codex loads no DMP hook, since it does not support the gate's "ask" answer yet, and `SECURITY.md` has a table of the hosts that run the gate.
  - Every skill sets `effort`: low for lookups, high for audits, max for three.
  - The SEO audits name Google's September 2026 spam update and the November and December 2026 core updates, with a review-by date a test enforces.
- ContentForge 4.7.2: the five claude.ai `.skill` uploads keep only the six frontmatter keys claude.ai accepts (they carried Claude Code's `effort` and `argument-hint`); the empty `hooks/hooks.json` is gone.
- SocialForge 1.31.2: the empty `hooks/hooks.json` is gone; `docs/MODEL-CURATOR.md` shows the resolver's answers for a retired and a deprecated model.
- CutForge 1.1.4: registry synced.
- All four: the model registry adds Claude Fable 5.2 and Mythos 5.2 (Active since 2026-11-09); the Hermes manifests say they were written for Hermes v0.15.2, not tested on later releases; the three plugins with a Claude Code workflow say it needs the Dynamic workflows row in `/config` on the Pro plan.
- Hermes bundle rebuilt from the pinned commits.
- Suite total 3,276 (DMP 1119 + CF 1066 + SF 838 + CutForge 187 + marketplace 66).

## [3.61.0] - 2026-12-01

Every dated fact re-read at its source, and a new opt-in connector in Digital Marketing Pro.

- Digital Marketing Pro 3.43.0:
  - The model registry, re-read at Anthropic's, OpenAI's and Google's pages on 2026-12-01: Claude Sonnet 4.5 retired (2026-11-30); Opus 4.5 deprecated, retiring 2027-01-22; `gpt-image-1.5` and `gpt-image-1-mini` retired (2026-12-01) with the new GPT Image 2.6 pair as their replacement; `gpt-image-2` deprecated (shutdown 2027-02-10); Veo 3.1's retirement moved to "May 4, 2027 or later". Synced to ContentForge, SocialForge and CutForge.
  - Compliance: India's DPDP Rule 4 (Consent Manager registration, 13 Nov 2026) and the FCC's TCPA revocation rule (25 Nov 2026) are in force; the EU AI Act's Digital Omnibus is named by its regulation number.
  - Instagram's and Facebook's limits re-checked (unchanged, still reported); review dates move to 2027-03-31.
  - cloro, an opt-in hosted MCP connector contributed by its makers (pull request #19): the answers ChatGPT, Google AI Mode, Bing AI Mode, Gemini and Meta AI give to a prompt, with their cited sources. Nothing connects unless you add it.
  - Fixes: two router tests and the registry sync script no longer break on a passed date or on Windows' `python3` stub; docs name the live-write gate hook that 3.42.0 added.
- ContentForge 4.7.1: registry synced; Facebook and Instagram re-checked; the weekly dated check also runs the registry's date test.
- SocialForge 1.31.1: registry synced; the Veo 3.1 reference gives the new retirement date; a new weekly dated check opens an issue when a model's date passes.
- CutForge 1.1.3: registry synced.
- Hermes bundle rebuilt from the pinned commits.
- Suite total 3,250 (DMP 1099 + CF 1060 + SF 838 + CutForge 187 + marketplace 66).

## [3.60.0] - 2026-11-07

Security fixes from the 2026-11-05 review of the three main plugins and this marketplace.

- Every entry is pinned to its release. The Claude Code and Copilot manifests carry `ref: "v<version>"` and the tag's full commit `sha`; the Codex manifest carries the `ref`. An install or update now takes the released commit, not the plugin's default branch. Cursor's and Grok's formats document no pin field, so those entries are unchanged. `tests/test_supply_chain.py` checks each pin, that the hosts agree, that the Hermes bundle folds the pinned commits, and (with network) that each tag points at its commit.
- `SECURITY.md` rewritten to match the repository: it ships listing manifests and the Hermes bundle (plugin code included), the supported row is 3.60.x, each advisory link points at its own repository, the data and key locations are each plugin's real ones (SocialForge's keychain and `credentials.json` included), and the connector list says which endpoints are third-party gateways, third-party services or community code. `tests/test_security_policy.py` keeps it current.
- Digital Marketing Pro 3.42.0: no skill or command pre-approves the shell beyond named local scripts; a PreToolUse hook makes Claude Code ask before each prepare, approve and fire step of a live write; the send, publish, launch and sync skills start only when the user runs them; every agent, skill and command treats fetched or client text as data; JSON options take `@file` or stdin and the docs pass JSON through a file; reference docs no longer describe approval-free sends; the CI job holding a secret pins its tool and action; the connector catalogue names who runs each endpoint.
- ContentForge 4.7.0: JSON options take `@file` or stdin and the docs pass JSON through a file; every agent and the skills and commands that read outside text carry the untrusted-content rule; the publish preview lists every outbound link and marks the unverified ones; `cf-publish` starts only when the user runs it; the auto-publish passage is gone.
- SocialForge 1.31.0: a key in the environment is never written to a file (only its variable name); a typed or piped key goes to the OS keychain when `keyring` is installed; the service-account file is used where it is, not copied; on Windows the credentials file is limited to your account with `icacls`; `--api-key` and `--api-secret` are refused; finalize, client review and approval reminders start only when the user runs them.
- CutForge is unchanged at 1.1.2 (now pinned to its v1.1.2 commit).
- Hermes bundle rebuilt from the pinned commits. Suite total 3,250.

## [3.59.0] - 2026-10-29

The work the 3.58.0 round deferred, finished.

- Digital Marketing Pro 3.41.0:
  - A zero-context review of client deliverables (`/digital-marketing-pro:check --goldfish`). `goldfish-review.py` writes one file holding only the deliverable, its brief and the brand profile, flags money figures the brief never states and benchmark rates with no source (exit 3), and gives the quality-assurance agent a prompt that names only that file. Hosts without subagents get a same-session form labelled weaker. Proposals, client reports, plans and summaries end with this step.
  - What AI crawlers actually did (`crawler-log-report.py`, in the agent-readiness audit). It reads the site's own access logs and checks each crawler request against the IP addresses its vendor publishes (OpenAI, Anthropic, Perplexity, Google, Microsoft, Apple): verified, spoofed or unverified. The logs stay on the machine and the report prints no full IP address; `--refresh-ranges`, which downloads the vendors' public lists, is its only network call.
  - New ad products wait on a dated watch list (`scripts/paid_products.json`, 15 rows) that says whether each was read at its source or only reported, and whether it is live or only announced. Among them are Meta Andromeda, Google campaign total budgets and AI Brief, TikTok's 2026-10-05 announcements, LinkedIn Qualified Leads Optimization, Pinterest Performance+ and X's ad-text rules.
  - Platform facts: TikTok's posting reference settles the caption (2,200 for a video; the 4,000 quoted elsewhere is a photo post's description), and five docs that still said 4,000 are corrected. Facebook's 63,206 and 477 are marked reported. Facebook Stories follow Meta's Page Stories API, and the formatter's story row takes 3 hashtags instead of 5. Bluesky's hashtag advice cites its lexicon. Threads links, text attachments and ghost posts, Instagram's "Your Algorithm" and an X Ads section are added.
- ContentForge 4.6.1: the TikTok caption note rests on TikTok's posting references instead of waiting for an in-app check. Only the cf-social-adapt hero skill changes.
- SocialForge 1.30.3: the TikTok note says where the 4,000 comes from; the limit stays 2,200 and the entry stays unsourced, because the page itself still doesn't load from here.
- CutForge is unchanged at 1.1.2.
- Hermes bundle rebuilt. Suite total 3,158 (CF 1037 + DMP 1063 + SF 812 + CutForge 187 + marketplace 59).

## [3.58.0] - 2026-10-28

Three independent audits (a fresh read of Digital Marketing Pro's and ContentForge's code, and a run of real customer tasks through their installed copies) and a review of the guidance against the vendors' own pages. Every fix in Digital Marketing Pro and ContentForge has a test that fails on the previous release.

- Digital Marketing Pro 3.40.0:
  - Creating a brand no longer overwrites an existing one: it refuses unless you pass `--force`, and never takes another brand's folder. Brand names outside the Latin alphabet (Hindi and Chinese are pinned in tests) get their own folders.
  - A user-supplied name can no longer steer a script outside its brand folder: `../`, colons and Windows device names are refused.
  - Non-Latin and emoji names no longer crash a script on Windows, whatever the console code page.
  - The quality gate applies each brand's own thresholds and blocks on a critical finding.
  - Scripts exit non-zero when they fail and explain bad input. Several behaviours are stricter (a blocked draft is exit 3, nothing to score is exit 4, and `build_skills_index.py` checks unless you pass `--write`); the UPGRADE-GUIDE lists each.
  - API keys go only to their vendor's own host.
  - Platform limits live in one dated file whose review dates fail a test before they go stale (Instagram's five-hashtag cap among them). The guidance was corrected against primary pages, among them Consent Mode v2, Google Ads' data-driven default, open rates under Apple Mail Privacy Protection, Threads ad formats, AI Mode and ChatGPT's reach.
  - The SEO, AEO, landing-page and campaign audits end with a table: each recommendation names its metric, the expected direction and a check-by date.
  - A key-based connector proves it works with one read-only call; connectors that run through MCP or OAuth answer `not_probeable` instead.
  - One glossary defines the AI-visibility metrics with their formulas.
  - `gpt-5.1` is marked deprecated in the shared registry (shutdown 2027-04-01, replacement `gpt-6-sol`); ContentForge, SocialForge and CutForge mirror it.
- ContentForge 4.6.0: a run's files stay inside the run, brands never share a folder, a feedback loop past its cap is refused, finalize re-runs the audit instead of trusting its record, and scripts that fail say so. The cf-social-adapt hero skill's platform specs are corrected; re-download it from the 4.6.0 release.
- SocialForge 1.30.2: a retired model's replacement now depends on the service, so a user on the Gemini API is never pointed at a model only Vertex AI serves. The shared model router is re-copied from Digital Marketing Pro 3.40.0.
- CutForge 1.1.2: the same per-service replacements.
- In all four plugins, an API key sent by a script no longer follows a redirect to another host.
- Each repository now creates its GitHub release automatically when its version changes, so the release shown on GitHub matches the one you install.
- Hermes bundle rebuilt. Suite total 3,121 (CF 1036 + DMP 1027 + SF 812 + CutForge 187 + marketplace 59).

## [3.57.8] - 2026-10-27

- Digital Marketing Pro 3.39.1 and SocialForge 1.30.1 (the same router file): when the router cannot read a provider's live list (offline, a timeout, provider trouble), a model you name is now checked against the deprecations record in the plugin's hint book as well as the shipped registry, and the stricter answer wins. Before, offline, a Gemini model that Google's page marks as shut down was sent with only a warning that the registry did not know it; now it is refused before anything is sent, naming the replacement. A model whose requests Google now routes to another is sent with a warning that the answer comes from that model. A model list still going after 20 pages is refused instead of being used short.
- SocialForge 1.30.1: a run served by Vertex AI ignores the Gemini API's deprecations record, because Vertex retires models on its own schedule.
- Hermes bundle rebuilt. Suite total 2,725 (CF 887 + DMP 882 + SF 741 + CutForge 156 + marketplace 59).

## [3.57.7] - 2026-10-27

- Digital Marketing Pro 3.39.0: the model router reaches Google. It reads the models your key can use from Google's own list, with the key in the `x-goog-api-key` header, and takes retirement and release dates from a record of Google's deprecations page, kept with its source and the date it was read. It never picks a preview, a moving `latest` alias, a dated snapshot or an endpoint Google now redirects to another model, and it refuses a model the page marks as shut down. No Digital Marketing Pro job uses Google yet; this plugin holds the router's canonical file. A replacement taken from a vendor's deprecations page is now named as the vendor's recommendation, not as the router's own pick.
- SocialForge 1.30.0: asset indexing picks the model that reads your brand photos with that router (an exact copy), from the models your Gemini key can use: the brand's pin, then `--model`, then the router, then the shipped default, tagged offline. The index records which model read each photo. A retired model, a rejected key or no usable model stops the run before any photo is sent. `.webp` photos are sent as `image/webp`.
- The registry-refresh script in Digital Marketing Pro 3.39.0, ContentForge 4.5.12 and SocialForge 1.30.0 sent the Gemini key as `?key=` in the URL, where proxies and server logs keep it, and read only the first page of Anthropic's and Google's model lists, so models on later pages could be reported as gone. The key now goes only in a header, every page is read, and a refused call is reported by its status alone.
- ContentForge 4.5.12: `feature_card.py` checks for matplotlib and Pillow before drawing and refuses, writing nothing. Before, it crashed without matplotlib and, without Pillow, left a card on disk it had not verified. The five hero `.skill` bundles are unchanged.
- Marketplace: a test compares every CutForge tool count in this README with CutForge's own README. The job table still said 48 tools; it now says 53.
- Hermes bundle rebuilt. Suite total 2,695 (CF 887 + DMP 868 + SF 725 + CutForge 156 + marketplace 59).

## [3.57.6] - 2026-10-27

- CutForge 1.1.1: `-h` / `--help` on any engine tool prints its usage and runs nothing, and an unknown option exits 2. Before, `--help` on some tools wrote sound files, generated demo media, re-mixed a film or began a model download, and others crashed. A test runs every tool's help with the network off and checks no project file changed. `new_project.py` exits 2 for a target inside the plugin folder or a folder that isn't empty. 53 engine tools; 156 tests.
- Hermes bundle rebuilt (its content is unchanged; CutForge installs on Hermes on its own). Suite total 2,580 (CF 863 + DMP 841 + SF 662 + CutForge 156 + marketplace 58).

## [3.57.5] - 2026-10-27

- CutForge 1.1.0: a paid voice or AI-art tool run without `--go` prints a quote and exits 4, spending nothing. The quote comes from a price read on the provider's own page and recorded with that page; a price expires after a week, and CutForge ships none. A run with `--go` must name the providers it was quoted for, and the budget cap is kept per currency. A `GO_AHEAD.txt` file no longer counts as the go, because an agent can create one. Speech models resolve through a copy of the suite's model registry, which refuses retired models and expired pins; Sarvam transcription moves off a model the vendor no longer lists; OpenAI speech without a model you name refuses, because its replacement runs only on the Realtime API. Setup requires Node 22, checks ffmpeg and the pinned Remotion, and prints pinned install commands. Windows fixes for shell-script line ends, byte-order marks and temp paths. Agent descriptions cut from about 2,212 to about 825 always-on tokens. 52 engine tools; 146 tests (from 53).
- Digital Marketing Pro 3.38.2: when the model router cannot reach a provider's list (offline, a timeout, provider trouble), a model you name is still checked against the shipped registry: a retiring one is kept with a warning naming its date and replacement, a retired one is refused before any request. Public files no longer name internal working notes, with a test that keeps it so.
- ContentForge 4.5.11 and SocialForge 1.29.11: the registry copy no longer cites a file a reader cannot open, with the same test.
- Hermes bundle rebuilt. Suite total 2,570 (CF 863 + DMP 841 + SF 662 + CutForge 146 + marketplace 58).

## [3.57.4] - 2026-10-27

- Digital Marketing Pro 3.38.1: four SEO skill descriptions (keyword clustering, comparing two Search Console exports, the 12-month plan, technical fixes) now name the jobs a blind routing test showed they were missing, with a test that keeps the words.
- Digital Marketing Pro 3.38.0: the AI-visibility checker picks its Claude and OpenAI models from each provider's own live model list, by model line or family and the capabilities the job needs, never by a stored name. It takes the newest model that is current, generally available and at least 14 days old; the same list on the same day gives the same answer. A model you name that is retiring is kept with a warning naming its retirement date; a retired one is refused before any request, with its replacement named. One list call per provider per week, none at install, and `MODEL_ROUTER_OFFLINE=1` makes none.
- Digital Marketing Pro 3.37.1: every privacy-law jurisdiction re-read at its source and stamped with the date and sources (the UAE, Saudi Arabia, Thailand and CASL text corrected); TikTok's 1 January 2027 cutoff for Legacy Manual Flow campaigns recorded, with a test that fails 30 days before a vendor deadline; no agent pins a model.
- Speech models join the shared model registry (Digital Marketing Pro 3.37.2, ContentForge 4.5.10, SocialForge 1.29.10): OpenAI, ElevenLabs and Sarvam text-to-speech and speech-to-text. No vendor's model list tells a speech model from a chat model, so each is a pin that expires within 92 days, and a test fails when one does. Each plugin's registry copy is now an exact mirror of the canonical file.
- Hermes bundle rebuilt. Suite total 2,459 (CF 860 + DMP 829 + SF 659 + CutForge 53 + marketplace 58).

## [3.57.3] - 2026-10-27

- Model lists refreshed from the vendors' own pages in all three plugins (Digital Marketing Pro 3.36.2, ContentForge 4.5.9, SocialForge 1.29.9): Claude Haiku 5.5 as the fast model, Gemini 4 Argon and Nano Banana 2.1 added, Gemini 2.5's status and an image model's shutdown date corrected, Claude Sonnet 4.5 marked for its 30 November retirement, retired ids removed after 90 days. New tests fail when a model passes its shutdown date, a shortcut points at a model that is going away, or the review date passes.
- Digital Marketing Pro 3.37.0: Google's Google-Agent and Google-GeminiNotebook fetchers in the agent-readiness audit (and its public hero skill), Cloudflare's block modes that can stop search crawlers, Bing's Topics Portfolio citation gaps, guidance on Google's Search generative AI control, and a Preferred Sources step.
- ContentForge 4.5.9: the one allowlisted connector command is pinned (deepl-mcp-server@1.3.14) and the allowlist check rejects anything unpinned. SocialForge 1.29.9: a fallback names the provider that actually failed; SocialForge passes the plugin directory's own validation profile.
- Hermes bundle rebuilt. Suite total 2,383 (CF 857 + DMP 759 + SF 656 + CutForge 53 + marketplace 58).

## [3.57.2] - 2026-10-27

- Digital Marketing Pro 3.36.1: compliance rules brought up to date from primary sources, ahead of their dates. India's DPDP Rules (G.S.R. 846(E), 13 Nov 2025) with their phasing: Consent Managers from 13 Nov 2026, core duties from 13 May 2027. The FCC's TCPA revocation rule (effective 25 Nov 2026). The EU AI Act Article 50(2) transitional deadline (2 Dec 2026) and the republishing rule. UK PECR changes under the Data (Use and Access) Act. California's current penalties, AB 853 and AB 566. Oklahoma and Alabama dates. A dated-obligations table with a "verified on" stamp per jurisdiction, and tests that fail when a date passes or a stamp goes stale.
- Hermes bundle rebuilt. Suite total 2,302 (CF 839 + DMP 747 + SF 605 + CutForge 53 + marketplace 58).

## [3.57.1] - 2026-10-27

- Connector setup offers only vendor-verified packages. `npx -y <name>` runs whatever is published under that name with the user's API keys in its environment, and most of the package names Digital Marketing Pro and ContentForge offered for connectors did not exist on npm or were published by unrelated third parties. Both plugins now give a runnable command only for a package the service's own vendor publishes, pinned to an exact version (Digital Marketing Pro: Pinecone, DataForSEO, DeepL; ContentForge: DeepL); every other connector says "no verified connector" and points to the vendor's own hosted connector where one exists, with no command and no credentials. Tests keep anything runnable inside the allowlist, and a weekly workflow checks each listed package still exists with the expected publisher (Digital Marketing Pro 3.35.9, ContentForge 4.5.8).
- Digital Marketing Pro 3.36.0: Meta's Marketing API v24.0 stops working on 10 November 2026; every platform API version now lives in one table with its sunset date (Meta v26.0, LinkedIn 202610 on the documented campaign path, Google Ads v26 without the retired developer token), tests fail 30 days before a sunset, and a weekly job runs them. The 24 agent descriptions are shorter (always-on cost down about 1,300 tokens).
- SocialForge 1.29.8: a quote names only providers that can run (Google Veo needs Vertex AI; a Gemini API key alone no longer quotes it), and a fallback to a provider you were not quoted stops and asks for a new quote instead of spending.
- ContentForge 4.5.8: under 2,000 always-on tokens; Instagram capped at 5 hashtags and Threads at one topic tag.
- All three install in one command on Claude Code 2.1.292+ and note that Python 3.10 reached end of life (they still run on it).
- Hermes bundle rebuilt. Suite total 2,295 (CF 839 + DMP 740 + SF 605 + CutForge 53 + marketplace 58).

## [3.57.0] - 2026-10-17

- CutForge 1.0.1 joins the marketplace in all five manifests: an open-source video creation and editing plugin, from raw footage to final cut (13 skills, 4 reviewer agents, a tested Remotion, ffmpeg and Python engine of 48 tools). 1.0.1 escapes two invisible joiner characters in its voice tool that Hermes Agent's install scanner reads as hidden text, and adds the suite's scanner guard.
- Marketplace descriptions name four plugins; the Codex listing is now "Neel's Plugins". README: the which-plugin diagram, the job table, the plugin table, install commands for every platform, costs (CutForge renders locally; Remotion's own licence) and the never-do list cover CutForge. CutForge is installed from its own repo on Hermes; the combined Hermes catalog listing is rebuilt at 3.57.0 with no content change.
- Tests: one `SUITE` list drives every sibling-truth check (skill counts in descriptions, the suite skills badge, the README table), and a new test fails if a listed plugin is missing from it. CutForge joins the expected source repos and the Hermes admission run.
- Suite total 2,188 (CF 803 + DMP 700 + SF 574 + CutForge 53 + marketplace 58).

## [3.56.7] - 2026-10-12

- The fresh-install smoke test's recheck of 3.56.6. SocialForge 1.29.7: credential setup with no key waited forever for input on Windows (Claude Code's Bash tool keeps stdin open, and `< NUL` looks like a console); it now reads a key only from a flag, the environment, an explicit `--api-key-stdin` or an explicit prompt, and otherwise stops at once with exit 2. ContentForge 4.5.7: a recovery command dropped its `--brand`/`--run-id` into the PowerShell comment when Python's path has a space; arguments now go inside the command. ContentForge and SocialForge pip hints take the same paste-anywhere shape. Digital Marketing Pro 3.35.8: PRIVACY.md's command for turning autopilot back to propose-only works from any folder, and its script-location guard covers every instruction file by default. All three: no text after a printed command, and no script reads stdin unless asked. SocialForge's test suite had written test entries to the user's real failure log on every run since that log was introduced; the ContentForge and SocialForge suites now run in temporary folders and fail if anything reaches a real one.
- Suite total 2,134 (CF 803 + DMP 700 + SF 574 + marketplace 57).

## [3.56.6] - 2026-10-12

- The fresh-install smoke test's recheck. All three plugins: a command a script prints pastes and runs in Git Bash (Claude Code's Bash tool on Windows) and PowerShell alike, from any folder: forward slashes, the script path always quoted, and a trailing comment telling PowerShell users to add `&` when the interpreter path has a space. A script that reports an error no longer exits 0: Digital Marketing Pro 3.35.7 fixes 15 scripts (utm-generator: 0 all built, 1 none, 3 partial; argument errors exit 2) and SocialForge 1.29.6 four (render_carousel without Playwright, edit_image, adapt_copy, credential setup). ContentForge 4.5.6: the script-location guard covers every instruction file by default (utils/loop-tracker.md had a relative path), and text-metrics no longer echoes a byte-order mark.
- Suite total 2,092 (CF 786 + DMP 694 + SF 555 + marketplace 57).

## [3.56.5] - 2026-10-12

- The fresh-install smoke test's final pass. All three plugins: a file a person or an agent writes is read whether or not it starts with a byte-order mark (PowerShell 5.1's default output, Notepad and Excel's "CSV UTF-8" all write one). Digital Marketing Pro 3.35.6: utm-generator silently reported every URL in such a CSV as missing; a PowerShell-written batch plan could not be approved (the hash is the same either way). ContentForge 4.5.5: audit-ledger could not read such a file, and the authorship check flagged the author's own first sentence as rewritten and blocked the run. SocialForge 1.29.5: generate-all's quote plan from PowerShell was refused. Every command a script prints is now absolute (the interpreter that is running and the script's full path), the script-invocation guards discover files at any depth, and DMP's quotes every `${CLAUDE_PLUGIN_ROOT}` path.
- Suite total 2,060 (CF 779 + DMP 680 + SF 544 + marketplace 57).

## [3.56.4] - 2026-10-12

- Second round from the fresh-install smoke test. Digital Marketing Pro 3.35.5: an outcome nobody can confirm is recorded as `unknown` (never `failed`, so nothing invites a resend), and the user closes it out after checking the platform; the write skills that send through a connected app's MCP retry only a request that provably never arrived, and after a timeout check the platform first; all 24 agents say where the scripts are. ContentForge 4.5.4 and SocialForge 1.29.4: every script runs from any folder (relative and unquoted script paths fixed, each guarded by discovery); SocialForge's generate-all keeps its quote plan in the month folder instead of `/tmp` (PowerShell could not find it), and a missing plan file is a clean refusal instead of a traceback.
- Suite total 2,035 (CF 770 + DMP 672 + SF 536 + marketplace 57).

## [3.56.3] - 2026-10-12

- Fixes from a fresh-install smoke test. Digital Marketing Pro 3.35.4: an approval record is released only when it is proven nothing was sent (a stalled reply could otherwise fire one approval twice); not-sent and unknown outcomes exit non-zero. SocialForge 1.29.3: every spending path quotes first and waits for "go" (edit-image had no quote), guarded by discovery. ContentForge 4.5.3 and all three: the script-location line names the Python to run; the hero skills say the same.
- Suite total 2,016 (CF 765 + DMP 665 + SF 529 + marketplace 57).

## [3.56.2] - 2026-10-12

- Hermes bundle rebuilt from the plugins' latest commits (DMP f84e7ba): Digital Marketing Pro's Agent Skills table gives each tool's documented skills folder (ten listed install commands were not in those tools' docs) and the HOL Guard referral badge is removed. No code changed.
- Suite total 1,980 (CF 762 + DMP 642 + SF 519 + marketplace 57).

## [3.56.1] - 2026-10-11

- Digital Marketing Pro 3.35.3: calendar-day creative-fatigue forecasts (community PR #17, credited) with CTR-only, newest-first and timestamped histories; `rank-monitor --features` reads a SERP snapshot from any provider's export.
- READMEs across the suite in one layout, with unverifiable comparisons and unsourced cost figures removed and new diagrams. Hermes bundle rebuilt.
- Suite total 1,980 (CF 762 + DMP 642 + SF 519 + marketplace 57).

## [3.56.0] - 2026-10-11

- One combined Hermes listing, as Hermes Agent's maintainers asked: `hermes/digital-marketing-pro/` bundles Digital Marketing Pro, ContentForge and SocialForge as `strategy/`, `content/` and `social/` skill groups (207 skills), copied from each release commit; `scripts/build_hermes_bundle.py` regenerates it deterministically; `tests/test_hermes_bundle.py` (17) rebuilds and compares it; the real Hermes validator passes it. Hermes-only: the three plugins stay separate everywhere else.
- Routing re-checked from a fresh install with no regressions; a trigger case for Digital Marketing Pro's `execute-action`.
- README: Hermes and OpenClaw install commands (the platform list said 9 but showed 7).
- Suite total 1,948 (CF 762 + DMP 613 + SF 516 + marketplace 57).

## [3.55.2] - 2026-10-10

- SocialForge 1.29.2: every paid path quoted (generate-post and interactive mode had none; the image-compositor agent refuses an unquoted paid call); previews described as one card per platform, badge off the artwork; no manifest names a file that does not ship.
- Digital Marketing Pro 3.35.2: every optional package pinned in one table; every missing-package message prints the exact command; two silent failures fixed; README automation examples, connector count (28) and output-folder layout corrected, plus six other docs.
- ContentForge 4.5.2: never-do panel states the audit-skip escape; no manifest names a file that does not ship.
- Suite total 1,928 (CF 762 + DMP 613 + SF 516 + marketplace 37).

## [3.55.1] - 2026-10-10

- SocialForge 1.29.1: platform previews show the image (every preview had shown a broken-image icon while reporting success); line breaks kept; `adapt_copy.py` counts inline hashtags against the limit and returns `post_text`. The standalone copy-adapter skill carries the same fix.
- ContentForge 4.5.1: the setup check enforces Python 3.10, the minimum the docs state.
- Documentation truth pass, all three plugins: stale install, key, brand-folder, `.mcp.json`, provider-chain, price, Python-version and count claims corrected; doc-count guards widened with planted checks; new diagrams, a real SocialForge preview, "Try this first" and "never do" sections, and a 200k-window tip. This README: a which-plugin diagram, a never-do panel, and three false claims removed.
- Suite total 1,891 (CF 759 + DMP 588 + SF 507 + marketplace 37).

## [3.55.0] - 2026-10-10

- Digital Marketing Pro 3.35.1, ContentForge 4.5.0, SocialForge 1.29.0: every point of the Hermes Agent catalog
  reviews (#132571-132573) fixed, each with a test run against the old code. No script installs packages on its
  own (pinned install commands are printed instead); every outside name that reaches a file path passes one
  containment check, enforced on every `--brand`, `--month`, `--run-id` and `--client` argument; DMP live writes
  need a single-use approval record bound to the exact request, and autopilot proposes by default; SocialForge
  quotes paid generation and waits for "go", and keys stay out of chat; C2PA signing pinned to c2pa-python 0.38.0
  and working again; PRIVACY.md completed in all three. Hermes's own validator passes all three.
- Suite total 1,871 (CF 753 + DMP 585 + SF 496 + marketplace 37).

## [3.54.0] - 2026-10-10

- ContentForge 4.4.1 and SocialForge 1.28.1: every skill and command description rewritten to one short line so
  both plugins fit Claude Code's skill-listing budget (model-visible listing, ContentForge 15,061 -> 3,824
  characters, SocialForge 10,525 -> 4,927; the first 4.4.0 / 1.28.0 figures, 14,846 -> 3,646 and 10,305 -> 4,745, left each plugin's workflow out). Seven side-effect skills are model-invocable again, each behind an
  Execution gate, with a guard in each plugin (before, five were reachable only through a wrapper
  command and two not at all). Together the three need 34,725 characters: that fits a 1M window;
  on a 200k window only the names fit, so set `skillListingBudgetFraction: 0.05` in `settings.json` to see descriptions. Digital Marketing Pro 3.34.0 does the same for its 170 descriptions (about 126,600 -> 25,974 characters), and its trigger evals moved from 80.5% to 90.5% of runs picking the right skill first.
- Suite total 1,716 (CF 715 + DMP 511 + SF 453 + marketplace 37).

## [3.53.2] - 2026-10-04

- ContentForge 4.3.1, Digital Marketing Pro 3.33.3, SocialForge 1.27.2: Hermes
  Agent's install-time security scan rated all three "dangerous", so Hermes
  refused to install them. Fixed in each plugin with a pattern guard.
- New `tests/test_hermes_admission.py` runs Hermes's own validator
  (`hermes_cli.plugin_validate`) over each plugin as git tracks it, when
  HERMES_SRC and HERMES_PYTHON point at a Hermes checkout and environment;
  it skips otherwise. It failed on the previous commits and passes now.
- Suite total 1,662 (CF 689 + DMP 496 + SF 440 + marketplace 37).

## [3.53.1] - 2026-10-04

- Digital Marketing Pro 3.33.2 and SocialForge 1.27.1: each had one new test
  that assumed the gitignored `.mcp.json` exists, so it failed when run from
  an installed copy (caught by verifying from the installed plugins). Fixed
  and the ignore rule itself guarded; test-only. Suite total unchanged.
- Suite total 1,655 (CF 687 + DMP 494 + SF 438 + marketplace 36).

## [3.53.0] - 2026-10-04

- **The opportunity build.** ContentForge 4.3.0, Digital Marketing Pro
  3.33.0 → 3.33.1 and SocialForge 1.27.0 across all five manifests (details in
  each repo's CHANGELOG). Descriptions now say 164 (DMP) and 21 (SF) skills.
- **Standalone hero skills** published: `contentforge-humanizer`,
  `digital-marketing-pro-agent-readiness`, `socialforge-copy-adapter`. New
  `tests/test_hero_parity.py` runs each hero's own suite against the current
  plugin checkout and fails on any failure or any skipped parity test (planted:
  an empty plugin dir makes the humanizer skip 7 parity tests, which fails).
- **Listing descriptions were unguarded.** They said "163 skills" and
  "20 skills" after both plugins grew; a new guard compares every
  "N skills" in every manifest description with the sibling repo (planted).
- README: v3.53.0 lede and release notes, Standalone skills table, badges.
- Suite total 1,655 (CF 687 + DMP 494 + SF 438 + marketplace 36).

## [3.52.0] - 2026-10-04

- **Codex marketplace repaired.** `.agents/plugins/marketplace.json` used the
  `{"source": "github", "repo": …}` shorthand; Codex silently drops it, so the
  marketplace added cleanly and listed ZERO plugins (`codex plugin add` →
  "not found"). Now `{"source": "url", "url": "https://github.com/….git"}` —
  reproduced and verified on codex-cli 0.145 (all three listed and installed
  from a scratch marketplace, then cleaned up). The Codex marketplace `name`
  changes `neels-marketing-plugins` → `neels-plugins` so the documented
  `@neels-plugins` suffix works everywhere. New guards: Codex source kinds,
  policy enums (closes the `ON_DEMAND` report, neels-plugins#1, already fixed
  in-file), and the name/command match.
- **Strict-validator clean.** `metadata.homepage/license/keywords` removed from
  `.claude-plugin/marketplace.json` (unknown keys; `claude plugin validate
  --strict` failed on Claude Code 2.1.289). Guarded.
- **README liveness guard fixed.** "Live" was "everything before ## What's
  new", so Quick Start, Available Plugins and Platform Compatibility — all
  placed below it — rotted unchecked (table showed CF 3.16.0 / DMP 3.15.0 /
  SF 1.13.1 and "21 skills, 35-pattern"). Live now = every section except the
  What's-new history; table versions pinned to the manifests.
- Plugins: CF 4.1.2 -> 4.2.0, DMP 3.31.1 -> 3.32.0, SF 1.25.1 -> 1.26.0.
- Suite total 1,224 (CF 524 + DMP 407 + SF 262 + marketplace 31).

## [3.51.2] - 2026-08-17

- **All five open community issues on digital-marketing-pro verified and fixed**
  (DMP 3.31.0 -> 3.31.1, CF 4.1.1 -> 4.1.2, SF 1.25.0 -> 1.25.1). #10:
  claim-verifier's percent regex only matched when a word character followed
  "%" — fixed with a lookahead, CLI-level tests added. #11: keyword_cluster's
  ASCII tokenizer split non-ASCII letters and exact-token Jaccard scored German
  compounds at 0.00 — Unicode tokenizer + compound-aware similarity, with an
  English-parity test bound. #13: engagement-workflow's allowed-tools omitted
  Task while its body mandates Task dispatch — fixed plus a repo-wide contract
  guard. #12: plugin.yaml said "158 skills" against 163 — fixed and the Hermes
  description joined the derived-count guard. #9: the `_readme` field in
  hooks/hooks.json fails Cowork plugin validation — rationale moved to
  hooks/README.md and the manifest schema-guarded in ALL THREE plugins.
  Reported by @jurazerr and @theepicsaxguy.
- Suite total 1,210 (CF 522 + DMP 402 + SF 260 + marketplace 26).

## [3.51.1] - 2026-08-17

- **ContentForge 4.1.0 -> 4.1.1 — the README goes global.** 11 full README
  translations (Hindi, Chinese, Japanese, Korean, Spanish, Portuguese, Arabic,
  Urdu, Tamil, Bengali, Russian), each version-stamped and guarded by a new
  translations test suite (a translation that silently falls behind the
  shipping version fails CF's suite); the real validated-run artifacts embedded
  in the README (rendered chart, humanizer before/after edits, 9.0/A scorecard
  SVG, CLEAN audit verdict); a full OpenAI-surfaces section (Codex walkthrough +
  honest ChatGPT/Agent Plugins 1.0 status); per-surface update commands for all
  nine platforms; author banner + sponsor call-to-action.
- Suite total 1,185 (CF 520 + DMP 381 + SF 258 + marketplace 26).

## [3.51.0] - 2026-08-17

- **Grok (xAI Build CLI) native support across the suite** — ContentForge 4.0.0 -> 4.1.0,
  Digital Marketing Pro 3.30.2 -> 3.31.0, SocialForge 1.24.2 -> 1.25.0. Every plugin repo
  now ships a first-class `.grok-plugin/` manifest pair (`plugin.json` with the
  `"skills"` pointer + a single-plugin `marketplace.json`), version-locked into its
  release-consistency suite; `grok plugin install indranilbanerjee/<plugin>` works
  directly, and Grok also reads the Claude Code manifests for compatibility.
- **Fifth marketplace manifest**: `.grok-plugin/marketplace.json` lists all three plugins
  (Grok format: per-plugin versions, no metadata block, `source: {source: "url"}`), and
  joins every cross-manifest drift guard — plugin sets, versions, and descriptions must
  now agree across five files. `grok plugin marketplace add indranilbanerjee/neels-plugins`
  is the marketplace lane.
- **ContentForge hero skills on claude.ai**: five skills (`cf-brief`, `cf-social-adapt`,
  `cf-translate`, `cf-video-script`, `cf-aeo-check`) ship as `.skill` release assets on
  the CF repo, built by `scripts/build-skill-assets.py` — deterministic zips with each
  skill's config/template dependencies bundled, refusing any skill whose prose references
  a file that wouldn't exist after upload.
- **Listing hygiene**: the CF marketplace description said "41-pattern AI humanizer" —
  stale against the 43-pattern catalog since CF v3.20.0, in all four manifests at once —
  rewritten to the 4.x lifecycle description; "41-pattern" joins the retired-branding
  guard needles (manifest + README-liveness variants). DMP marketplace description now
  lists Grok.
- Suite total 1,179 (CF 514 + DMP 381 + SF 258 + marketplace 26).

## [3.50.0] - 2026-08-17

- **ContentForge 3.33.4 -> 4.0.0 — the lifecycle release.** Production, measurement, and
  planning become one auditable system: cf-audit findings recorded durably
  (audit-ledger.py, schema-validated) and read by cf-calendar/content-refresh across
  sessions; cf-aeo-check history feeds the freshness model; each run's verified link
  inventory merges into brand_pages (conversion pages only staged — a CTA is a human
  decision); the pipeline contract declared as data (config/pipeline-graph.json,
  drift-guarded both directions — encoding it surfaced six under-declared inputs); and
  cross-run telemetry with recurrence floors informs drafter briefs while never touching
  a gate. README rewritten end to end with SVG diagrams and a from-a-real-run example.
  Design specs for the living link graph and per-brand claim library committed —
  specified before built, per the two standing cautions. No breaking changes.
  Suite total 1,158.

## [3.49.2] - 2026-08-16

- **ContentForge 3.33.3 -> 3.33.4** — figure furniture is not prose, and the conclusion is
  not the references. The same live customer-perspective run exposed two more measurement
  conventions: approved figures' alt texts and captions counted as body prose (a run would
  fail its own audit for describing its charts properly), and the keyword-in-conclusion
  check read the file tail — the References section — instead of the Conclusion. Both
  fixed with regression tests proven against the shipped module. Suite total 1,124.

## [3.49.1] - 2026-08-16

- **ContentForge 3.33.2 -> 3.33.3** — a valid anchor the measurement could not see. The
  first fully-live customer-perspective pipeline run produced a diagram whose VISUAL anchor
  carried `->` arrows in its description, and the marker parser's `[^>]` character class
  stopped at the first `>` — a generated asset would have read as unanchored at Gate 8
  despite Phase 3.5 doing everything right. Same class fixed in the .docx renderer's
  INTERNAL-LINK parser. Regression tests proven against the shipped parser. Suite total 1,120.

## [3.49.0] - 2026-08-16

- **The documentation truth pass, suite-wide** (CF 3.33.2, DMP 3.30.2, SF 1.24.2). A
  from-zero audit of every live document in all four repos found every doc-count guard
  pattern-blind — numbers phrased just outside the regex rotted for weeks while tests
  passed. This repo was the worst offender: the README lede still announced the July 7
  release (v3.16.0) six weeks and 32 versions later, the suite badges said 196 skills /
  502 tests against a 205-skill / 1,091-test reality, and the plugin table advertised
  "21 skills · 35-pattern" for ContentForge (22 skills, 43-pattern) and "16 skills" for
  SocialForge (20) — the exact regression the manifest-description guard was built for,
  alive in the one file that guard never read. Fixed everywhere, and every repo's guard
  grew the patterns that escaped it: script counts, "N SKILL.md files", plugin-name-
  qualified counts, comparison-table rows, AGENTS.md currency (version + all 8 surfaces),
  CF phase-count consistency, and — here — README liveness guards (lede must name the
  current release; suite badges and table rows re-derived from the sibling repos when
  checked out; retired branding needles banned from live sections). Suite total 1,116.

## [3.48.1] - 2026-08-16

- **All three plugins: richer Agent Plugins 1.0 listing metadata + submission bundles**
  (CF 3.33.1, DMP 3.30.1, SF 1.24.1). Root manifests carry the official schema's full optional
  set (homepage, repository, license, keywords), and each repo now holds
  `docs/distribution/submission-bundle.md` — listing copy, starter prompts, and the 5+3 test
  cases the Anthropic and OpenAI directories require. Suite total 1,101.

## [3.48.0] - 2026-08-16

- **The run-audit discipline reaches all three plugins** (DMP 3.30.0, SF 1.24.0; CF shipped its
  auditor in 3.33.0). DMP: `scripts/run-audit.py` re-derives the content-engine's five gates from
  the artifacts — humanize re-measured fresh instead of read off the scorecard, no scan JSON in
  the file authorship.py measures, voice distances actually inside the gate a ready-declaration
  claims — and the contract requires it before `status: ready`. SF: `scripts/delivery_audit.py`
  is Step 0 of /finalize-month — ledger vocabulary, history arithmetic, ghost posts,
  force_finalized surfaced as violations, FINAL files existing non-empty, loadable failure log,
  honest cost totals. Every claim a pipeline makes about being finished is now re-derived from
  disk in all three plugins. Suite total 1,101.

## [3.47.0] - 2026-08-16

- **ContentForge 3.32.0 -> 3.33.0** — the run auditor ships, and the audit is the price of the
  word "completed". `scripts/run-audit.py` re-derives every gate of a finished run from its
  artifacts (scaffolding in the body, unanchored assets, ghost paths, stale authorship records,
  ledger regressions, scores that don't back their decisions, statuses hiding blocked
  publications), and `finalize --status completed` refuses without a fresh CLEAN verdict —
  `--skip-audit` stamps the skip into the manifest instead of staying silent. Plus
  `scripts/feature_card.py`: a deterministic 1200×630 og:image card from the brand's own recorded
  colors and the real title, closing the last blocker class that had no pipeline-native exit.
  Also final: **ContentForge keeps its name permanently** (user decision) — submissions to the
  official directories can proceed under `contentforge`.

## [3.46.0] - 2026-08-16

- **All three plugins -> Agent Plugins 1.0** (CF 3.32.0, DMP 3.29.0, SF 1.23.0). OpenAI's
  vendor-neutral plugin standard (2026-08-06; ChatGPT, Codex, Cursor, GitHub Copilot, VS Code,
  Kiro) is now a first-class target across the suite: root `plugin.json` on the closed schema,
  version-synced and test-guarded in every repo; `${PLUGIN_DATA}` accepted wherever the
  `CLAUDE_*` names were read (a compliant non-Claude host previously resolved no data directory
  at all). ContentForge additionally gains the **portable execution lane** — on platforms
  without subagent dispatch the 11-phase pipeline runs sequentially in one conversation, each
  agent contract read as phase instructions, same artifacts and gates — plus the visual-layer
  contract reconciliation (the "embeds only approved images" wording that once produced a
  zero-image deliverable is gone everywhere), a reviewer RE-REVIEW MODE, and honest attribution
  for schematics. Suite total 1,057.

## [3.45.1] - 2026-08-16

- **ContentForge 3.31.0 -> 3.31.1** — an independent validation sweep re-tested the newest code
  adversarially and found the 3.31.0 newline tolerance planting the very churn it was built to
  prevent: an LF-composed multi-line replacement substituted verbatim into a CRLF body left mixed
  line endings, and fixing that exposed the twin — verify's literal containment check would then
  accuse the correctly applied fix of regression. Replacements now adopt the convention of the text
  they replace, and verify/resolve compare with the matcher's own tolerance. 4 plant-checked tests.

## [3.45.0] - 2026-08-16

- **ContentForge 3.30.0 -> 3.31.0** — the gate's evidence was not evidence. Gate 4 cited
  `fix-ledger.py validate` exiting 0 as proof a correction ledger was sound, but `validate` never
  opened the draft: a ledger whose every find string matched nothing was well-formed and passed —
  the hollow-gate defect the ledger was built to cure, reproduced inside the cure. Found by a
  validation agent running the shipped contract against a planted draft. `validate --target` now
  proves every correction can land, and Gate 4 requires it. Also: line endings were unmentioned and
  load-bearing (a find string written with LF matched nothing in a CRLF artifact and reported a
  silent not_found), plus a `requires_rework` class for a missing section no substitution can write,
  a `superseded` status so a loop keeps "Phase 3 fixed it" distinguishable from "it was lost", and a
  written definition of what counts as a correction.

## [3.44.0] - 2026-08-16

- **ContentForge 3.29.0 -> 3.30.0** — the remedy for a stale correction manufactured a false
  accusation. When a fix's find string no longer matched, the contract said to correct it by hand
  and mark it applied — but `verify` checks the item's `replace` text against the body, so a
  hand-correction in different words verified as `regressed`, which Phase 8 escalates to "a later
  phase undid this correction". A real remediation would have accused five of eleven corrections of
  sabotage that never happened. New `fix-ledger.py resolve` re-points `replace` at what was actually
  written, keeps Phase 4's wording, and refuses if that text is not in the file. Plus an
  `already_satisfied` status for zero-byte cases, `verify --out` writing UTF-8 bytes after a reviewer
  silently copied mojibake out of a Windows console and called it verbatim, `source_id` for a Phase 4
  issue carrying two find/replace pairs, and a `blocked` status for a run that is APPROVED and
  unpublishable.

## [3.43.0] - 2026-08-15

- **ContentForge 3.27.0 -> 3.29.0** — two releases from running the plugin against itself. **3.28.0:**
  the reader was being shown the production instructions. A delivered article carried three raw
  `[VISUAL-PLACEHOLDER: ...]` lines mid-page while three valid charts sat on disk embedded nowhere —
  Phase 3.5 never replaced them with `<!-- VISUAL: id=... -->` anchors, so Phase 8 had nowhere to
  insert the assets. Our own earlier fix is what hid it: `body_word_count` had been taught to exclude
  placeholder lines, which removed the only thing in the pipeline that touched them. Excluding
  something from a measurement can delete the last signal that it exists. Also: a deletion could not
  be expressed in the fix ledger, `loop_history` was documented but never written, Accuracy Confidence
  had an undefined denominator, and Phase 4 was asked to check outline adherence against an artifact
  its INPUTS never provided. **3.29.0:** the publication gate was undone at the last step —
  `mark_complete` hardcoded `status: "completed"` and named published copies from the tracking row's
  title, so a `DRAFT-` blocked deliverable published under an ordinary name with a row reading
  "completed". Plus a burstiness "target" printed into the client-facing appendix that exists nowhere
  in the pipeline, a display-name/slug mismatch that created a second brand tree, and a scorecard
  template that would render APPROVED with no sign the piece was unpublishable.

## [3.42.0] - 2026-08-15

- **ContentForge 3.26.0 -> 3.27.0** — Phase 4's corrections had nowhere to go, so the pipeline
  lost them. A completed run was audited against its own artifacts: Phase 4 passed while holding
  8 carry-forward corrections with exact find/replace strings, one was applied, and Phase 6.5
  later reworded a flagged sentence into a wider claim than the one Phase 4 had rejected. Phase 7
  recovered six by grepping the finished article, missed a seventh whose string had drifted, and
  recorded them in a `mandatory_before_publish` field that appears nowhere in the plugin — so
  Phase 8 delivered a finished-looking .docx with every item outstanding. No agent misbehaved:
  Phase 4's only documented destination for a fix list was "when looping back", Phase 5's input
  list said the fixes were already applied, and Phase 5's Critical Rule forbade making them.
  New `scripts/fix-ledger.py` carries corrections as a machine-readable ledger — applied verbatim
  by script, guarded by the authorship record, re-verified after every later phase, and enforced
  at Phase 8, where unresolved blockers stop the piece being called ready rather than stopping it
  being produced. A find-string that no longer matches blocks loudly instead of passing silently.

## [3.41.0] - 2026-08-15

- **ContentForge 3.25.0 -> 3.26.0** — the crash-recovery path could not see the crash it exists
  for. An interrupted run had a complete, APPROVED Phase 7 review on disk while `resume`
  reported `next_phase: 7`, because `get_status` never scanned the run directory. It now
  reports `orphaned_artifacts` with a reconciliation note. Also: checkpointing was not
  byte-stable on Windows (LF/CRLF churn changed file hashes and broke a recorded provenance
  sha256), Gate 8 asked for three appendices while its config required four, and there is now a
  rule for a subagent that finishes its work and returns no report. The run itself passed all
  38 contract checks.

Suite: 950 tests across the four repos (CF 335 · DMP 358 · SF 237 · marketplace 20).

---

## [3.40.0] - 2026-08-15

Three plugin releases from running each pipeline end to end and auditing what came out.

- **ContentForge 3.24.0 -> 3.25.0** — a self-orchestrated 10-phase run produced a draft that
  measured 1,223 words (PASS) one way and 1,390 (FAIL) another, because "word count" never said
  whether the H1, metadata block and `[VISUAL-PLACEHOLDER: …]` production lines counted.
  `body_word_count` now excludes scaffolding that never publishes, and the Pipeline Contract
  states the method. The run also verified the 3.24.0 report-location fix in the wild:
  authorship exit 0, 16/16 verbatim, Phase 7 approved at 8.3.
- **Digital Marketing Pro 3.27.0 -> 3.28.0** — a brand-setup → content-engine run found five
  contract defects, including a `brand_voice_match` gate that was unfailable as written (it
  asked for a 1.5-point deviation from a scorer whose distance is bounded at 1.0) and a
  `seo_complete` criterion no pre-launch brand could ever satisfy.
- **SocialForge 1.21.0 -> 1.22.0** — a full-pipeline run with no credentials found three real
  silent failures behind the "nothing fails silently" claim: a preview renderer reporting
  success for a nonexistent image, an image generator exiting 0 after every provider failed,
  and a structured failure record that was never written to disk. Plus six prices quoted from
  memory in the setup skill, against the plugin's own rule.

Suite: 944 tests across the four repos (CF 329 · DMP 358 · SF 237 · marketplace 20).

---

## [3.39.0] - 2026-08-15

Listing bump for two plugin releases that came out of a calibration pass and a
full end-to-end pipeline run.

- **ContentForge 3.23.3 -> 3.24.0** — the Humanization Report was being written into
  `phase-6.5-humanized.md`, the file `authorship.py` measures sentence-by-sentence. A live
  probe run produced 104 `ai_added` sentences and `may_claim_authored: false`, denying an
  author credit for work they had actually done. Report moves to `phase-6.5-report.md`.
  Gate 3 also gained `body_word_count`, because `word_count` was counting the reference list.
- **Digital Marketing Pro 3.26.2 -> 3.27.0** — `llm_favored_word` was one of three signals
  allowed to move the humanize gate, and measured against 272 chunks of prose published
  before ChatGPT existed it fired **only** on the human class. Removed from the gating set,
  kept advisory. The gate's documentation now states what it actually proves: measured, it
  fails 0 of 39 published human documents and catches 0 of 18 unedited model documents.

Suite: 908 tests across the four repos (CF 324 · DMP 340 · SF 228 · marketplace 20).

---

## [3.38.0] - 2026-08-14

Load-test corrections plus a new class of guard that only this repo can run.

**The bug.** A verification harness — every script smoke-tested, then an
adversarial input battery against the text-processing surface — found the
authorship matcher was quadratic: 0.47s at 100 sentences, 11.43s at 500. Its
difflib prefilter pruned almost nothing in the case that matters, because when a
draft genuinely contains the author's sentences every pair looks promising. A
long client whitepaper would have hung the phase. Rewritten as a hash-indexed
verbatim pass plus fuzzy matching over the remainder only, bounded by a length
test derived from difflib's own ratio formula: **5000 sentences in 0.07s**, with
paraphrase detection and the one-to-one duplicate guard unchanged.
ContentForge 3.23.2 -> 3.23.3, DMP 3.26.1 -> 3.26.2.

**The new guard — `tests/test_cross_plugin_consistency.py`.** The
self-containment rule means ContentForge and DMP each carry their own copy of
the structural scan and the authorship matcher. That rule is right, but two
hand-maintained implementations of one spec drift, and neither plugin's suite
can compare them without violating the rule it exists to protect. This repo can:
its whole job is the three plugins together. The guard compares findings,
numbers, bands, thresholds and verdicts across both copies, and carries a
guard-on-the-guard asserting its own corpus actually reaches a live band — the
first version silently passed a planted threshold drift because every test
document was too short to exercise it. Now plant-verified three ways.

Suite total: 884 -> 900 tests (marketplace 12 -> 20).

## [3.37.0] - 2026-08-14

Field-test corrections. Five probes run against the INSTALLED plugins rather
than the repos: the ContentForge humanizer on a planted draft, SocialForge's
copy-adapter on a brief that invited the banned phrasing, DMP's content-creator
against DMP's own new gate, and both scanners against a published human essay.

**What held.** The humanize gate passes DMP's own generated article, a
published human essay, and hand-written copy at 0% flagged paragraphs, while
AI-shaped copy still fails at 66.7%. ContentForge's author-exemption passed
10/10 planted traps: the author's own "heres the thing" survived verbatim while
an AI-added one was deleted, 12 churned entities were removed, nothing was
fabricated, and all 5 author sentences came through with 0 rewritten and 0
dropped. SocialForge's copy-adapter wrote zero significance markers and caught
itself using two near-variants, cutting both.

**What was fixed.** ContentForge 3.23.1 -> 3.23.2 and DMP 3.26.0 -> 3.26.1: the
aphorism proxy was flagging ordinary factual sentences and rating good writing
HIGH — which in ContentForge feeds the reviewer's Readability sub-score. It now
excludes context-dependent sentences and no longer drives the advisory rating at
all. ContentForge's humanizer also gained turn budget (15 -> 22); the field-test
run exhausted its budget before emitting the review sheet.

Suite total: 877 -> 884 tests.

## [3.36.1] - 2026-08-14

ContentForge 3.23.0 -> 3.23.1: completes the self-contradiction sweep (three
more places the conversational profile advised what the humanizer removes).

## [3.36.0] - 2026-08-14

Craft upgrades across all three plugins, mined from a public anti-detector
skill and rebuilt as quality tooling rather than evasion tooling.

**ContentForge 3.22.0 -> 3.23.0** — Patterns 42 (significance markers, deleted
never reworded) and 43 (soft-adverb tags) join the catalog, now 43 patterns.
Auditing for 42 caught CF recommending the exact phrasing its humanizer strips
in three files; all fixed, with a guard that fails if any file recommends what
the catalog removes. New `--source-draft` mode carries the author's own
sentences through verbatim and exempt from every pattern, with
`scripts/authorship.py` blocking if any were paraphrased or dropped. New
entity-development structural proxy, fixed by developing specifics rather than
deleting them. 273 -> 310 tests.

**digital-marketing-pro 3.25.0 -> 3.26.0** — The `humanize_passed` gate had no
implementation behind it: no catalog, no agent, no script defined what a
"flagged paragraph" was. New `scripts/ai-tell-scan.py` is that measurement, and
gates on only the three tells precise enough to gate on — a gate that fails
hand-written copy is worse than an undefined one. Authorship preservation and
entity development mirrored. 294 -> 327 tests.

**socialforge 1.20.0 -> 1.21.0** — Significance markers forbidden in captions as
a writing rule on the copy-adapter. No scanner added, deliberately: caption
copy has no document structure to measure, and a test pins that reasoning so
the absence reads as a decision rather than a gap. 221 -> 228 tests.

No watermark detection or removal anywhere in the suite, permanently — guard-
tested in all three repos. Suite total: 801 -> 877 tests.

## [3.35.0] - 2026-08-13

**The provenance layer goes suite-wide: DMP v3.25.0 + SocialForge v1.20.0.**
The CF v3.22.0 disclosure-and-structure layer mirrored with per-product
right-sizing. DMP: ai_disclosure in every brand profile (uncertain=>disclose
fail-safe), content-engine applies it inside the publish-ready body,
structural-tell-scan.py reports StoryScope-derived structural findings as a
pure advisory section of /check (never affects PASS/WARN/BLOCKED). SF: the
monthly delivery manifest carries a vendor-neutral AI-assistance note;
per-post disclosure stays with platform-native AI labels; the long-form
structural scan deliberately not mirrored (captions have no document
structure). No watermark detection or removal anywhere in the suite —
permanently. DMP 281 -> 294, SF 214 -> 221. Marketplace v3.34.0 -> v3.35.0.
CF (v3.22.0) unchanged.

## [3.34.0] - 2026-08-13

**ContentForge v3.22.0 — honest provenance + the structural tier.** Response
to Claude's new text watermarking and the StoryScope structural-detection
findings, built on transparency: an author-optional, vendor-neutral
AI-assistance disclosure layer (claude-surfaces default with an
uncertain=>disclose fail-safe, always, or off — recorded in run.json either
way), a Tier-2 structural scan (moralizing, template symmetry, specificity,
stance, rhythm — with spans, advisory-never-a-gate), and a two-tier review
sheet showing human editors exactly where drafts still read machine-made.
No watermark detection or removal — permanently. CF suite 248 -> 273.
Marketplace v3.33.0 -> v3.34.0. DMP (v3.24.0) and SF (v1.19.0) unchanged.

## [3.33.0] - 2026-08-13

**SocialForge v1.19.0 — nothing fails silently anymore.** Structured failure
records across the provider layer (every fallback rung records who was tried,
at which stage it stopped, and the fix); video generation becomes a real
three-rung chain with credential-aware routing — its first execution caught a
live SDK bug that had broken every Veo call. Adversarial sweep fixed six
defects proven live (fail-open compliance gate, ghost posts + non-atomic
approval ledger, duplicate asset ids, credential destruction on corrupt
files, retired-model alias leak, unescaped review gallery). New 20th skill
/ingest-performance feeds ideate-month's wins rung from platform analytics
with sample floors and honest no_clear_wins verdicts. SF suite 177 -> 214.
Marketplace v3.32.0 -> v3.33.0. DMP (v3.24.0) and CF (v3.21.1) unchanged.

## [3.32.0] - 2026-08-12

**ContentForge v3.21.1 — express keeps the craft.** The express lane's default
phase set now includes the structure/proofread pass (Gate 5) and the
41-pattern humanizer (Gate 6.5): they are craft, not ceremony, and express's
speed comes from intake replacing the research hunt. Default skips are now
only visuals and SEO (re-addable with full gates); craft passes drop only on
explicit --skip-structure / --skip-humanizer. Craft-default invariant
test-pinned. CF suite 247 -> 248. Marketplace v3.31.0 -> v3.32.0. DMP
(v3.24.0) and SF (v1.18.0) unchanged.

## [3.31.0] - 2026-08-12

**ContentForge v3.21.0 — the Express Lane, battle-tested.** A verified-only
second lane through the pipeline (fact-check + validation + review gates kept,
polish phases skippable-with-flags), an execution battle-test of the quality
machinery with planted defects (all three probes passed; two independently
caught real source drift), all 22 descriptions trigger-dense + guard, a
rename-readiness kit, and a vendor-neutrality guard. CF suite 224 -> 247.
Marketplace v3.30.0 -> v3.31.0. DMP (v3.24.0) and SF (v1.18.0) unchanged.

## [3.30.0] - 2026-08-12

**Digital Marketing Pro v3.24.0 — the timing ladder.** Posting/send-time
scripts rebuilt: first-party history (--history, sample floors, only path to
high confidence) over dated population baselines (stamped, medium-capped,
refuse when stale); 2026 platform mechanics + per-recipient STO doctrine in
every output. DMP suite 269 -> 281. Marketplace v3.29.0 -> v3.30.0. CF and SF
unchanged.

## [3.29.0] - 2026-08-12

**Digital Marketing Pro v3.23.0 — capability-first translation.** The last
hardcoded-vendor surface reworked: the language router resolves translation
services at run time (brand preference -> connected MCP servers -> refusal
ladder) instead of shipping a four-vendor routing table; vendor-neutrality
guard added. DMP suite 253 -> 269. Marketplace v3.28.0 -> v3.29.0. CF and SF
unchanged.

## [3.28.0] - 2026-08-12

**Digital Marketing Pro v3.22.0 — the Routing Layer.** All 163 skill
descriptions rewritten trigger-dense (the description IS the routing layer for
a model-invoked skill), written against each full SKILL.md as an honesty audit,
guarded by a new density test. DMP suite 248 -> 253. Marketplace v3.27.1 -> v3.28.0.
CF (v3.20.0) and SF (v1.18.0) unchanged.

## [3.27.1] - 2026-08-12

DMP v3.21.0 -> **v3.21.1** (EOL-independent depth-contract byte counts; the
installed-copy drift false-alarm fixed same day). Marketplace v3.27.0 -> v3.27.1.

## [3.27.0] - 2026-08-12

**Digital Marketing Pro v3.21.0 — the Flagship Contract.**

DMP v3.20.0 → **v3.21.0** across all 4 marketplace.json files; marketplace v3.26.0 → **v3.27.0**. CF (v3.20.0) and SF (v1.18.0) unchanged.

DMP v3.21.0 highlights: market-benchmark provenance (28 docs live-verified and
as-of-stamped; new `benchmark_book.py` refuses stale quotes), a machine-verified
depth contract (`skills-index.json`: 108 skills execute scripts / 12 gated / 43
guided, drift-tested), model resolution that carries registry age and refuses
unknowns, intent-first `/help` routing, and an end-to-end engagement capstone
smoke test. Suite 212 → 248.

Also fixed here: this CHANGELOG had silently stopped at 3.16.0 (see the
catch-up entry below), and a new marketplace test now fails if the manifest
version ever ships without a CHANGELOG entry again.

## [3.17.0 – 3.26.0] - 2026-07-08 → 2026-08-12 (retroactive catch-up)

Ten marketplace releases shipped without CHANGELOG entries — the drift class
this repo exists to prevent, living in its own changelog. Chronicled
retroactively in one entry; per-plugin details live in each plugin's own
CHANGELOG:

- **DMP** v3.15.0 → v3.20.0 (July market refresh; line-by-line audit v3.17.0;
  registry reconciliation + source-anonymity guard v3.17.1; creator-craft wave
  v3.18.0–v3.20.0: goal-filter/story-mine/signal-mine/lead-magnet-ideas,
  video-packaging, video ad scripting into the quality machinery — 163 skills).
- **CF** v3.16.0 → v3.20.0 (Reliability & Truth; interconnection audit; client-site
  intelligence + grounding-first humanizer v3.19.x; E-E-A-T byline layer; video
  script fact-check gate + spoken-language pass + scorecard v3.20.0).
- **SF** v1.13.1 → v1.18.0 (suite parity; live price book + model book + EU AI Act
  Article 50 disclosure v1.15.0/v1.16.0; CTA mechanism fix + /ideate-month
  v1.17.0; vendor-neutral research intake v1.17.1; hook-first video scaffold
  v1.18.0).
- **Marketplace repo**: first test suite (11 tests), FUNDING.yml, sponsor tiers,
  doc-count guards.

## [3.16.0] - 2026-07-07

**Digital Marketing Pro v3.15.0 — the Reliability & Truth release.**

DMP v3.14.1 → **v3.15.0** across all 4 marketplace.json files; marketplace v3.15.0 → **v3.16.0**. CF (v3.16.0) and SF (v1.13.1) unchanged.

### Changed

- Digital Marketing Pro entry version → 3.15.0 in `.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/`, `.github/plugin/` marketplace.json
- DMP description: "25 agents" → "24 agents" (competitor-intelligence merged into competitive-intel)
- Marketplace metadata version → 3.16.0 in `.claude-plugin/`, `.cursor-plugin/`, `.github/plugin/` marketplace.json
- README: version badge → 3.16.0, total-tests badge 320 → **404** (DMP 207 + CF 143 + SF 54), new hero + What's-new entry, DMP plugin row refreshed from stale v3.8.0-era text to current facts (158 skills / 24 agents / 86 scripts / 169 refs / 18 commands / 207 tests), stale SF row version 1.12.1 → 1.13.1

### Notes

- DMP v3.15.0 is a full-repo audit fixing ~200 findings: shared `_common.py` ends the storage split-brain, a doc-vs-argparse contract linter (`check_skill_contracts.py`) locks skill invocations to real flags, all 18 execution skills carry uniform typed-approval gates + `disable-model-invocation: false` (closes DMP issue #6), the Tessl review workflow moved to the `tessl review` CLI (closes DMP issue #8), and `embed-c2pa.py --ai-disclosure` adds the EU AI Act Article 50 assertion. DMP tests 123 → 207.

---

## [3.15.0] - 2026-07-07

**ContentForge v3.16.0 — the Reliability & Truth release.**

CF v3.15.3 → **v3.16.0** across all 4 marketplace.json files; marketplace v3.14.1 → **v3.15.0**. DMP (v3.14.1) and SF (v1.13.1) unchanged.

### Changed

- ContentForge entry version → 3.16.0 in `.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/`, `.github/plugin/` marketplace.json
- CF description updated: "11 quality gates" → "10 quality gates" (honest count after the audit), "29-pattern" → "35-pattern AI humanizer"

### Notes

- CF v3.16.0 is a five-layer deep-audit implementation: checkpoint/resume wired into the master skill, file-based phase handoff contract, measured quality gates via `text-metrics.py`, placement-based SEO gate (density retired), Phase 6→6.5 protected-structure manifest, EU AI Act Article 50 disclosure step, TikTok/Bluesky/YouTube Shorts social specs, `_common.py` script hardening (Cowork sync-path fix, atomic writes, UTF-8 guard), .docx image embedding + TOC. CF tests 53 → 143; suite total 320.

## [3.14.1] - 2026-06-28

**Suite-wide README-sync patch + test-coverage extension. Catches the drift class v3.14.0 shipped with.**

DMP v3.14.0 → **v3.14.1** + CF v3.15.2 → **v3.15.3** + SF v1.13.0 → **v1.13.1**.

After v3.14.0 shipped, user flagged that several README sections across the suite still showed stale version refs (DMP's `## Supported surfaces (v3.13.1)` heading + Cowork badge anchor + a 2nd internal anchor + a "What's new" section still ending at v3.13.0; CF's Release notes still ending at v3.15.0; SF's "Current Release" body still describing v1.12.0 content under a v1.13.0 heading). DMP's release-consistency tests were missing the section-heading + anchor-sync + What's-new-freshness checks that CF/SF already had.

### Fixed per plugin

- **DMP** — `## Supported surfaces` heading + 2 anchor links + 3 missing What's new entries (v3.14.1 + v3.14.0 + v3.13.1)
- **CF** — added v3.15.3 + v3.15.2 + v3.15.1 entries to "## Release notes"
- **SF** — rewrote "Current Release (v1.13.1)" body with actual v1.13.0 / v1.13.1 content; v1.12.x demoted to "Earlier" sub-sections
- **Marketplace** — added this v3.14.1 entry + bumped 4 marketplace.json files

### Added (DMP test_release_consistency.py, +3 tests; 120 → 123)

Closes the test-coverage gap permanently for DMP:

- `test_readme_supported_surfaces_heading_matches_canonical` — locks `## Supported surfaces (vX.Y.Z)` heading to canonical
- `test_readme_supported_surfaces_anchor_links_match_canonical` — verifies all `#supported-surfaces-v…` anchor links match
- `test_readme_whats_new_section_includes_canonical_version` — verifies the README "What's new" section actually mentions the currently-shipping version

Pre-flight: ran the new tests against the v3.14.0 README state — confirmed they would have caught all 4 staleness issues.

### Suite totals after this release

- 8 native platforms (unchanged) + 35+ documented Agent Skills clients
- **230 tests passing** (DMP 123 + CF 53 + SF 54) — was 222
- 195 skills across the suite (unchanged)

---

## [3.14.0] - 2026-06-28

**June 2026 market-refresh sweep — DMP v3.14.0 + CF v3.15.2 + SF v1.13.0.**

A coordinated suite-wide refresh triggered by user request to cross-check what shipped, broke, or got deprecated in the marketing-tech ecosystem since the last refresh on 2026-06-09. Every finding verified against primary sources before any code change (Anthropic / OpenAI / Google AI / Google Ads / Google blog / EU Commission).

### Digital Marketing Pro v3.13.1 → **v3.14.0**

The deepest update in the cycle. Coverage:

- **Meta Graph API bumped v20.0 → v24.0** across `scripts/connector_resolver.py` (4 callsites). All pre-v24 Meta Marketing API calls were scheduled to fail 2026-06-09 — DMP's v20 hits would have started returning HTTP 400/410.
- **Google Ads API v24.1 + v24.2 documented** in `skills/paid-advertising/google-ads.md` — new experiment types (ADOPT_AI_MAX / ADOPT_BROAD_MATCH_KEYWORDS / OPTIMIZE_ASSETS / PMAX_REPLACEMENT_SHOPPING), `mobile_device_platform` segment, `GENERATE_LANDING_PAGE_TEXT` asset automation, first-class Local Services Ads via `google_local_services_info`, beta MultiPartyAuthReview.
- **EU AI Act Code of Practice second-draft refresh** in `skills/context-engine/eu-code-of-practice.md` — Section 1 two-layered marking, Section 2 dropped AI-generated-vs-AI-assisted taxonomy, operational readiness checklist for Aug 2 applicability date.
- **I/O 2026 additions** to `skills/aeo-audit/SKILL.md` (Information Agents for AI Pro/Ultra subscribers) + `skills/local-seo/SKILL.md` (Google Agentic Booking expansion to local services / home repair / beauty / pet care).
- DMP-specific test added: `test_retired_falls_forward_unconditionally` (114 → **115 tests** passing).

### Suite-wide changes (applied to all 3 plugins)

- **Model registry rebuilt** against vendor primary docs (47 entries):
  - Anthropic: added `claude-opus-4-8` (now recommended frontier), `claude-opus-4-6`, `claude-opus-4-5-20251101`; corrected `claude-sonnet-4-5-20250929` (was mis-marked deprecated, actually active per Anthropic page); deprecated `claude-opus-4-1-20250805`; retired `claude-opus-4-20250514` + `claude-sonnet-4-20250514`.
  - OpenAI: added `gpt-5.5`, `gpt-5.5-pro`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-image-2`; deprecated full GPT-5 family + o3 family (shutdown 2026-12-11).
  - Google: added `gemini-3-pro-image` (GA), `gemini-3.1-flash-image` (GA), `gemini-3.1-pro-preview`, `gemini-3.1-flash-lite`, `veo-3.1-generate-preview`; deprecated Gemini 2.5 family (shutdown 2026-10-16) + Imagen 4 (2026-06-15); retired Gemini 2.0 family + Gemini 3 preview image variants + Veo 2/3 family.
- **Resolver hardened** — `scripts/resolve_model.py` now unconditionally rewrites `retired` model IDs to their `replacement_id` (previously only `deprecated` status fell forward). New test covers this.
- **`--check-params` scanner** added to `scripts/resolve_model.py` — flags any Python file passing `temperature` / `top_p` / `top_k` near Claude Opus 4.7+ targets (those return HTTP 400). Pre-flight scan across all 3 plugins clean.
- **`docs/MODEL-CURATOR.md` refreshed** with current alias resolutions + new § "Parameter compatibility — Claude Opus 4.7 and later".
- **18 alias re-pointings** flow through to every dependent script automatically — `latest-text-anthropic` now → claude-opus-4-8, `latest-text-openai` → gpt-5.5, `latest-image-google` → gemini-3-pro-image (was a retired preview ID), `latest-video-google` → veo-3.1-generate-preview, `latest-image-photoreal-google` → gemini-3-pro-image (Imagen 4 retired path).

### ContentForge v3.15.1 → **v3.15.2** (docs-only sync)

Receives the suite-wide model registry + MODEL-CURATOR + resolver updates. Zero pipeline change. 53/53 tests passing.

### SocialForge v1.12.1 → **v1.13.0** (resolver-routed)

Receives suite-wide updates. `scripts/generate_video.py` and `scripts/compose_creative.py` already route through the resolver, so the corrected `latest-video-google` (→ Veo 3.1 preview) and image aliases flow through automatically. Zero hardcoded ID changes needed. 54/54 tests passing.

### Marketplace v3.13.1 → **v3.14.0**

- All 4 `marketplace.json` files bumped (top-level metadata.version 3.13.1 → 3.14.0; DMP 3.13.1 → 3.14.0; CF 3.15.1 → 3.15.2; SF 1.12.1 → 1.13.0)
- README hero callout + What's new section refreshed with v3.14.0 summary
- Total-tests badge stays at 222 (DMP 115 + CF 53 + SF 54)

### Verified against primary sources

- [Claude model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) — Opus 4.7+ param 400 + Opus 4.1 deprecation + active model list
- [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations) — GPT-5 family + o3 sunset Dec 11
- [Gemini deprecations](https://ai.google.dev/gemini-api/docs/deprecations) — 2.5 family Oct 16 + 2.0 retired Jun 1 + image preview retired Jun 25
- [Gemini changelog](https://ai.google.dev/gemini-api/docs/changelog) — 3.5 Flash GA May 19 + Nano Banana 2 GA May 28 + Veo 2/3 retired Jun 30 + Imagen 4 deprecated Jun 15
- [Google Ads API release notes](https://developers.google.com/google-ads/api/docs/release-notes) — v24.1 May 13 + v24.2 June 24
- [EU Commission Code of Practice (2nd draft)](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-second-draft-code-practice-marking-and-labelling-ai-generated-content) — 5 Mar 2026
- [Google I/O 2026 Search announcements](https://blog.google/products-and-platforms/products/search/search-io-2026/) — Gemini 3.5 Flash Search backbone + Information Agents + Agentic Booking expansion

### Suite totals after this release

- 8 native platforms (unchanged) + 35+ documented Agent Skills clients
- **222 tests** passing (DMP 115 + CF 53 + SF 54) — was 221
- 195 skills across the suite (unchanged)

---

## [3.13.1] - 2026-06-09

**Suite-wide test-infrastructure polish: CF v3.15.1 + SF v1.12.1.**

Mirrors DMP's v3.13.1 release-consistency suite into the other two plugins. Same pattern, same defensive-test style. DMP unchanged at v3.13.1.

### ContentForge v3.15.0 → **v3.15.1**

- New `tests/test_release_consistency.py` (+30 tests; CF total **23 → 53** passing).
- Covers: 7-manifest version sync, README version-badge sync, README "Just shipped" callout sync, README `## Supported surfaces (vX.Y.Z)` section sync, CHANGELOG header sync, byte-identical descriptions across 5 Claude-family manifests, description mentions actual `21 skills` count, README test-count badge matches reality, 7 native-platform install commands present, 12 critical README sections present, every internal anchor link resolves.
- README hero "Just shipped" callout updated for v3.15.1 + 53 tests.
- Test badge bumped 23 → 53.

### SocialForge v1.12.0 → **v1.12.1**

- New `tests/test_release_consistency.py` (+31 tests; SF total **23 → 54** passing).
- Same checks as CF plus one extra: `## Current Release (vX.Y.Z)` section header must match canonical version (SF's release-notes layout puts the current release in a top-level heading rather than CF's "Release notes" subsection).
- **Description sharpening**: all 5 Claude-family manifests now lead descriptions with `16 skills` — improves marketplace search relevance + the new test enforces the count going forward.
- **Fixed**: broken internal anchor `#current-release-v182` (pointed at a renamed v1.8.2 section) re-pointed at the live Current Release section.
- README hero "Just shipped" callout updated for v1.12.1 + 54 tests.
- Test badge bumped 23 → 54.

### Marketplace v3.13.0 → **v3.13.1**

- All 4 `marketplace.json` entries (Claude / Cursor / Codex / Copilot) bumped: top-level metadata.version 3.13.0 → 3.13.1, CF plugin entry 3.15.0 → 3.15.1, SF plugin entry 1.12.0 → 1.12.1. DMP unchanged at 3.13.1.
- README hero callout + plugin table refreshed with current version numbers, current skill counts, current test counts.
- README badges: version 3.13.0 → 3.13.1, total tests 160 → 221.

### Suite totals after this release

- **All 3 plugins on 8 native platforms** (unchanged from v3.13.0)
- **221 tests passing** across the suite (DMP 114 + CF 53 + SF 54) — was 160 before
- **195 skills** across the suite (DMP 158 + CF 21 + SF 16) — unchanged

---

## [3.13.0] - 2026-06-09

**Suite-wide multi-harness parity: CF v3.15.0 + SF v1.12.0 — Hermes + OpenClaw + tests for both.**

DMP already shipped Hermes + OpenClaw + tests in v3.13.0/v3.13.1. This release brings ContentForge + SocialForge into parity so the whole suite behaves consistently across all 8 native platforms.

### ContentForge v3.14.0 → **v3.15.0**

- Native Hermes Agent plugin — `plugin.yaml` + `__init__.py` at repo root. Adapter walks `skills/` and registers all 21 ContentForge skills via `ctx.register_skill()`. Defensive coding (stdlib only, never raises). Install: `hermes plugins install indranilbanerjee/contentforge`.
- Native OpenClaw manifest — `openclaw.plugin.json` at repo root. `skills: ["./skills"]`. Install: `openclaw plugins install git:github.com/indranilbanerjee/contentforge`.
- Test suite (0 → 23): Hermes adapter validation + OpenClaw manifest validation + cross-manifest version consistency. `python tests/run_all.py` → 23/23 passing.
- README "Supported surfaces" table: 6 rows → 8 (added Hermes + OpenClaw) + 35+ Agent Skills platforms callout.

### SocialForge v1.11.0 → **v1.12.0**

- Native Hermes Agent plugin — `plugin.yaml` + `__init__.py` at repo root. Adapter walks `skills/` and registers all 16 SocialForge skills. Install: `hermes plugins install indranilbanerjee/socialforge`.
- Native OpenClaw manifest — `openclaw.plugin.json` at repo root. Install: `openclaw plugins install git:github.com/indranilbanerjee/socialforge`.
- Test suite (0 → 23): same structure as CF. `python tests/run_all.py` → 23/23 passing.
- README "Supported surfaces" table: 6 rows → 8 + 35+ Agent Skills platforms callout.

### Suite total now

- Native platforms across all 3 plugins: **8** (Claude Code · Cowork · Codex · Cursor · Copilot CLI · Antigravity · Hermes · OpenClaw)
- Documented Agent Skills coverage: **41+ platforms** for any of the 3 plugins
- Test suites across the 3 plugins: **DMP 114** + CF 23 + SF 23 = **160 tests passing**
- Marketplace bumped to v3.13.0 covering all 3 entries

### Files changed
- `digital-marketing-pro` unchanged at **v3.13.1**
- `contentforge` v3.14.0 → **v3.15.0**
- `socialforge` v1.11.0 → **v1.12.0**
- 4 marketplace JSONs: top-level metadata.version 3.12.1 → 3.13.0

## [3.12.1] - 2026-06-09

**DMP v3.13.1 — Test infrastructure hardening + user-friendliness polish. No runtime changes.**

DMP bumped 3.13.0 → **3.13.1**. CF + SF unchanged.

### What's new in DMP v3.13.1

- **Test suite expanded: 70 → 114 (all passing).** Three new modules with stdlib-unittest:
  - `tests/test_release_consistency.py` (25 tests) — catches cross-manifest version drift, README badge staleness, CHANGELOG out-of-sync, install commands going missing, critical sections going missing, broken anchor links. The Troubleshooting section's 8-platform coverage is auto-verified.
  - `tests/test_hermes_edge_cases.py` (10 tests) — Hermes adapter under adverse conditions: missing skills/ directory, empty skills/, malformed YAML frontmatter, `ctx.register_skill` raising per-skill, `ctx=None`, colliding skill names. The adapter never crashes.
  - `tests/test_openclaw_manifest.py` hardened (6 new tests) — deeper schema validation, kebab-case id check, cross-manifest id-name consistency.
- **New README "Get started in 5 minutes (non-developer path)"** — 5-step Cowork-based install for marketers who don't live in a terminal. From "click marketplace link" to "12-Part Strategy Flow running" without touching the command line.
- **New README "Troubleshooting"** — covers common install + first-run issues for all 8 native platforms. Every issue has the exact fix command.

### Files changed
- `digital-marketing-pro` v3.13.0 → **v3.13.1**
- All 4 marketplace JSONs bumped: top-level metadata.version 3.12.0 → 3.12.1, DMP entry 3.13.0 → 3.13.1
- ContentForge unchanged at v3.14.0
- SocialForge unchanged at v1.11.0

## [3.12.0] - 2026-06-09

**DMP v3.13.0 — Multi-harness expansion: native Hermes Agent + OpenClaw + 40+ Agent Skills platforms.**

DMP bumped 3.12.1 → **3.13.0**. CF + SF unchanged.

### What's new in DMP v3.13.0

Research-first build pass — every native-manifest claim verified against the platform's official spec docs before any code shipped:

- **Native Hermes Agent plugin** — `plugin.yaml` + `__init__.py` at the DMP repo root. The Python adapter walks `skills/` at register time and exposes all 158 marketing skills to Hermes via `ctx.register_skill()`. Defensive coding (stdlib only, never raises). Install: `hermes plugins install indranilbanerjee/digital-marketing-pro`. Targets Hermes Desktop v0.15.2 (public preview June 2 2026).
- **Native OpenClaw manifest** — `openclaw.plugin.json` at the DMP repo root. Required `id` + `configSchema`, optional `skills: ["./skills"]` points OpenClaw at our 158 marketing skills. Install: `openclaw plugins install git:github.com/indranilbanerjee/digital-marketing-pro`.
- **35 additional Agent Skills platforms documented** in README — Goose (Block), OpenHands, OpenCode (sst), Junie (JetBrains), Gemini CLI (Google), Roo Code, Cline / Windsurf, Kiro, Amp, Letta, Mux (Coder), Factory, Workshop, Tabnine, Mistral Vibe, Emdash, Superconductor, Ona, VT Code, Qodo, Piebald, Autohand Code CLI, pi, Command Code, TRAE (ByteDance), Firebender, bub, fast-agent, nanobot (HKUDS), Vita, Snowflake Cortex Code, Databricks Genie Code, Laravel Boost, Spring AI, Agentman, Google AI Edge Gallery.
- **Test count: 49 → 70.** 21 new stdlib-unittest tests cover the Hermes `plugin.yaml` schema, `__init__.py` import + `register(ctx)` against mock context (all 158 skills register), graceful-degradation on bad ctx, and the OpenClaw manifest schema (id + configSchema required, skills field points at `./skills`, no unexpected fields). All passing.

Native platforms: **6 → 8**. Documented Agent Skills coverage: **6 → 41+**. Zero impact on existing Claude Code / Cowork / Codex / Cursor / Copilot / Antigravity behavior — each platform reads its own manifest path and ignores the others.

### Files changed
- `digital-marketing-pro` v3.12.1 → **v3.13.0**
- All 4 marketplace JSONs bumped: top-level metadata.version 3.11.1 → 3.12.0, DMP entry 3.12.1 → 3.13.0
- ContentForge unchanged at v3.14.0
- SocialForge unchanged at v1.11.0

## [3.11.1] - 2026-06-08

**Documentation + discoverability polish — DMP v3.12.1. No runtime changes.**

Added across the suite for market-readiness and search visibility:

- **Marketplace README "Which plugin do I need?" decision matrix** at the top — three-row job-to-be-done table mapping each user goal to the right plugin (DMP / CF / SF) with a one-line summary of what's in each box. Sets up the suite-level value proposition before the longer surface-by-surface install instructions.
- **Marketplace README "Who this suite is for"** — audience-segmented table covering agencies, in-house teams, automation builders, solo consultants, growth teams, and compliance-led marketers.
- **Recent-release callout** at the top of marketplace README so visitors see freshness signal immediately.
- **Total-skills-across-suite badge** (195) for top-of-fold scale signal.
- **GitHub repo descriptions refreshed** across all 4 repos (DMP / CF / SF / marketplace) for stronger Google search snippets — DMP now correctly says 158 skills (was claiming 150) plus audience callout ("for agencies & in-house teams") + "Cowork team-persistent" badge.
- **GitHub topics refreshed** with SEO-targeted additions: `claude-skills`, `marketing-agency` on all 4 repos.

DMP shipped corresponding docs upgrade as v3.12.1 (audience use-cases section, comparison-vs-alternatives table, real-workflow copy-paste examples, recent-release callout, 2 new FAQ entries, fixed stale v3.8.0 anchor).

## [3.11.0] - 2026-06-08

**DMP v3.12.0 — Cowork persistence, fallback models, model-freshness, tests.**

DMP bumped 3.11.0 → **3.12.0**. CF + SF unchanged.

### What's new in DMP v3.12.0

Research-grounded hardening pass after web research confirmed that `${CLAUDE_PLUGIN_DATA}` is NOT persistent across Anthropic Cowork sessions (GitHub issue #51398). Highlights:

- **New `/digital-marketing-pro:cowork-setup` skill + command** — routes brand state through a Google Drive MCP so profiles, plans, and reports survive across Cowork sessions. Mirrors the ContentForge `cf-cowork-setup` pattern. Multi-team isolation via per-team folder names.
- **`fallbackModel` resilience chain** in `settings.json.example` — Sonnet 4.7 → Sonnet 4.6 → Haiku 4.5. Uses Claude Code v2.1.152's `fallbackModel` setting.
- **`requiredMinimumVersion: 2.1.157`** in plugin.json — Claude Code refuses to load DMP on older builds.
- **Model-registry freshness + Cowork+Drive routing status** added to `/digital-marketing-pro:doctor`.
- **`disable-model-invocation: true`** on 5 true side-effect commands (execute-action, cowork-setup, resume, check, output-folder) for context efficiency.
- **3 "Read all" eager-load anti-patterns fixed** + Context efficiency callouts on 3 more top-heaviest skills.
- **CI line-count guard** (`scripts/skill-line-check.py`) keeps every SKILL.md under the documented 500-line guideline.
- **Test suite** — 49 stdlib-unittest tests covering resolve_model, drive-sync-state, plugin-metadata, skill-line-check, connector_resolver. **All 49 passing.**

Skill count: 157 → **158**.

### Files changed
- `digital-marketing-pro` v3.11.0 → **v3.12.0**
- All 4 marketplace JSONs bumped: top-level metadata.version 3.10.0 → 3.11.0, DMP entry 3.11.0 → 3.12.0
- ContentForge unchanged at v3.14.0
- SocialForge unchanged at v1.11.0

## [3.10.0] - 2026-06-04

**DMP v3.11.0 — SEO skill expansion + workflow discipline.**

DMP bumped 3.10.1 → **3.11.0**. CF + SF unchanged.

### What's new in DMP v3.11.0

- **3 new SEO skills + 3 new Python scripts:**
  - `/digital-marketing-pro:keyword-cluster` — pillar+spokes architecture via SERP-overlap clustering with 4-gate quality scorecard
  - `/digital-marketing-pro:backlink-gap` — competitor backlink-gap analysis with link-prospect priority scoring
  - `/digital-marketing-pro:seo-drift` — snapshot diff across GSC / GSC AI / rank trackers / AEO probes
- **`/digital-marketing-pro:seo-plan` is now a Confirm-Then-Dispatch dispatcher** — reads fresh specialist outputs (≤30 days), scores 4 pillars (Technical / Content / Topical / AI Search), uses the weakest pillar as the next quarter's lead theme
- **Numbered intermediate-file output convention** standardised across 5 heavy SEO workflows — every skill writes `00-input.md`, `01-...md`, …, `PLAN.md` so downstream skills can consume any intermediate file
- **Quality scorecards** with named gates added to 5 heavy skills — outputs don't ship `status: ready` until gates pass
- **Tips & caveats sections** added to 10 SEO skills total

Skill count: 154 → **157**. 194/194 skills still pass Codex `[a-z0-9-]+` regex.

### How to update

```bash
/plugin update digital-marketing-pro@neels-plugins
/reload-plugins
```

If on Cowork / claude.ai / Desktop: Plugins panel → Update.

## [3.9.1] - 2026-06-04

**Coordinated patch: DMP icon + composerIcon for awesome-codex-plugins listing.**

- **DMP: 3.10.0 → 3.10.1** — adds `assets/icon.svg` + `.codex-plugin/plugin.json` `interface.composerIcon`. Closes [DMP issue #4](https://github.com/indranilbanerjee/digital-marketing-pro/issues/4) — listing in [awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) (375★).
- CF / SF unchanged.

## [3.9.0] - 2026-06-04

**Coordinated platform refresh: DMP v3.10.0 + SF v1.11.0.**

Triggered by genuine platform changes April–early June 2026 (GSC AI Performance Report, Google Ads API v24, GA4 AI Assistant channel, C2PA 2.3/2.4, EU Code of Practice on AI-generated content).

### Plugin version bumps

| Plugin | Was | Now |
|---|---|---|
| Digital Marketing Pro | 3.9.0 | **3.10.0** (skill count 153 → 154) |
| ContentForge | 3.14.0 | 3.14.0 (no change — these refreshes don't touch CF) |
| SocialForge | 1.10.0 | **1.11.0** |

### What's new across the suite

- **DMP:** new `/digital-marketing-pro:gsc-ai-performance` skill for the GSC AI Performance Report (rolled out 3 June 2026, UK first); new `skills/context-engine/eu-code-of-practice.md` reference doc for Article 50 voluntary Code of Practice; updates to `aeo-geo`, `aeo-audit`, `c2pa-metadata`, `paid-advertising` (Google Ads API v24 breaking changes), `analytics-insights` + `attribution-report` (GA4 AI Assistant channel).
- **SF:** `c2pa-sign` skill updated for C2PA Content Credentials 2.3 expanded formats (live video, plain text, OGG Vorbis, large AVI, EXIF) and C2PA Spec 2.4 `c2pa.ai-disclosure` assertion.

### Research provenance

Findings verified against primary sources (`developers.google.com`, `blog.google`, `support.google.com`, `digital-strategy.ec.europa.eu`, `c2pa.org`, `spec.c2pa.org`). Adversarial fact-checking applied before any code change. See DMP v3.10.0 CHANGELOG for full citation list.

### How to update

```bash
/plugin update digital-marketing-pro@neels-plugins
/plugin update socialforge@neels-plugins
/reload-plugins
```

If on Cowork / claude.ai / Desktop: Plugins panel → Update.

## [3.8.0] - 2026-05-27

**Coordinated minor release: distribution & context-efficiency polish across all three plugins.**

Marketplace `metadata.description` and the three per-plugin entries trimmed to ~150 chars each — the description shown in the marketplace browser now reads as one clear sentence per plugin, with long-form positioning living in each plugin's README and `interface.longDescription` (Codex).

### Plugin version bumps

| Plugin | Was | Now |
|---|---|---|
| Digital Marketing Pro | 3.8.1 | **3.9.0** |
| ContentForge | 3.13.0 | **3.14.0** |
| SocialForge | 1.9.1 | **1.10.0** |

### Changed across all three plugins

- Install-UI descriptions ~150 chars (one clear sentence) — was 600–2000 chars
- READMEs rewritten pain-first — open with the real scenario the plugin solves, then state the features
- GitHub repo topics curated to 20-max with platform-skill topics added (`cursor-plugin`, `copilot-cli-plugin`, `gemini-cli-extension`, `google-antigravity`, `claude-cowork`)
- Context-efficiency callout added to top-10 heaviest skills per plugin (grep-before-read pattern; `${CLAUDE_PLUGIN_DATA}` directory-list-before-open; offset+limit on partial reads)

### Validation

- 190/190 skills pass Codex `[a-z0-9-]+` regex (all 3 plugins)
- All SKILL.md frontmatter intact (name matches folder, description ≤ 1024 chars)
- All 5 platform manifests parse cleanly (`.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.github/plugin/plugin.json`, `gemini-extension.json`)
- All 4 marketplace JSONs parse cleanly (`.claude-plugin/`, `.agents/plugins/`, `.cursor-plugin/`, `.github/plugin/`)

### How to update

```bash
/plugin update digital-marketing-pro@neels-plugins
/plugin update contentforge@neels-plugins
/plugin update socialforge@neels-plugins
/reload-plugins
```

If on Cowork / claude.ai / Desktop: Plugins panel → Update.

## [3.7.1] - 2026-05-27 (coordinated patch: SF connectors-reference + corrected v3.7.0 framing)

**Correction (also 2026-05-27)**: the original v3.7.1 release notes framed this as a Cowork install hazard fix in DMP + SF. That framing was wrong. `.mcp.json` is gitignored in all 3 plugin repos (so credentials never get committed) — my local copies had drifted to populated state, but the published install bundles have never contained `.mcp.json`. Cowork install state for v3.7.0 was already safe; this v3.7.1 patch ships zero functional change to the install path.

What this release **does** add (genuine value):

- **SocialForge gains `.mcp.json.connectors-reference`** — previously SF only shipped `.mcp.json.example` (older naming); now matches DMP + CF naming. 10 connectors with corrected Gmail/Calendar URLs (the old `.claude.com` URLs were retired May 2026, would 404).
- Coordinated patch version bumps so all manifests reference consistent versions.

### Plugin version bumps

- `plugins[digital-marketing-pro].version`: 3.8.0 → **3.8.1**
- `plugins[contentforge].version`: 3.13.0 (unchanged)
- `plugins[socialforge].version`: 1.9.0 → **1.9.1**
- `metadata.version`: 3.7.0 → **3.7.1**

### What did NOT change

- v3.7.0's 5-surface native manifests across all 3 plugins unchanged
- Zero changes to any runtime files (skills, agents, commands, scripts, hooks)
- Marketplace install commands + Cowork install path unchanged
- Marketplace structure unchanged

### Lesson recorded to memory

`.mcp.json` is gitignored across all 3 plugins. Future "Cowork install hazard" checks must inspect the published GitHub artifact (`curl https://raw.githubusercontent.com/<owner>/<repo>/<branch>/.mcp.json`), not local dev state. If the file returns HTTP 404, the plugin has no MCPs auto-connecting — that's the safe state, not a bug.

## [3.7.0] - 2026-05-27

**Real native manifests for 5 verified agent surfaces across the suite.** Coordinates the suite-wide build-out: all three plugins ship verified-real manifests for OpenAI Codex, Google Antigravity 2.0, Cursor 2.5+, and GitHub Copilot CLI in this release.

### Per-surface support (verified-real schemas)

| Surface | Manifest path per plugin | Marketplace path in this repo | Schema source |
|---|---|---|---|
| Claude Code (CLI + IDE extensions) + Anthropic Cowork | `.claude-plugin/plugin.json` | `.claude-plugin/marketplace.json` | Claude Code published format |
| OpenAI Codex (CLI + IDE + App) | `.codex-plugin/plugin.json` | `.agents/plugins/marketplace.json` | `developers.openai.com/codex/plugins/build` |
| Cursor 2.5+ | `.cursor-plugin/plugin.json` | `.cursor-plugin/marketplace.json` | `cursor.com/schemas/cursor-plugin/plugin.json` |
| GitHub Copilot CLI | `.github/plugin/plugin.json` | `.github/plugin/marketplace.json` | `docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating` |
| Google Antigravity 2.0 (CLI + IDE) | `gemini-extension.json` (repo root) | (No marketplace concept — install per-plugin via URL) | Per Google's `gemini-cli-extensions/data-agent-kit-starter-pack` reference |

### Plugin version bumps (all coordinated with this release)

- [digital-marketing-pro v3.8.0](https://github.com/indranilbanerjee/digital-marketing-pro/releases/tag/v3.8.0)
- [contentforge v3.13.0](https://github.com/indranilbanerjee/contentforge/releases/tag/v3.13.0)
- [socialforge v1.9.0](https://github.com/indranilbanerjee/socialforge/releases/tag/v1.9.0)
- `metadata.version`: 3.6.0 → **3.7.0** (minor — visible positioning shift)

### Added

- `.agents/plugins/marketplace.json` — Codex marketplace catalog with 3 plugins. Users run `codex plugin marketplace add indranilbanerjee/neels-plugins`.
- `.cursor-plugin/marketplace.json` — Cursor marketplace catalog with 3 plugins (for Team marketplace + monorepo install patterns).
- `.github/plugin/marketplace.json` — GitHub Copilot CLI marketplace catalog. Users run `copilot plugin marketplace add indranilbanerjee/neels-plugins`.

### Changed

- `.claude-plugin/marketplace.json` — metadata.description rewritten to advertise 5 verified surfaces with real install commands per platform. Each plugin's description bumped to reflect v3.8.0 / v3.13.0 / v1.9.0 state.
- `README.md` — version badge 3.6.0 → 3.7.0; added "5 agent surfaces" badge; rewritten hero line; added per-platform install command block under the plugin table; new v3.7.0 callout. Plugin table version cells bumped (DMP 3.7.13 → 3.8.0, CF 3.12.11 → 3.13.0, SF 1.8.5 → 1.9.0) with concise updated descriptions.

### Not changed

- Marketplace structure, primary install command (`/plugin marketplace add indranilbanerjee/neels-plugins`), Cowork install path (Plugins UI panel) — all unchanged.
- Zero changes to any plugin's runtime files (skills/, commands/, agents/, scripts/, hooks/, .mcp.json).
- All 3 plugins behave byte-identically in Claude Code + Cowork to their previous release.

### Pre-flight verified

- 190/190 skills across the suite (153 DMP + 21 CF + 16 SF) pass the Codex `[a-z0-9-]` regex
- SKILL.md frontmatter `name:` field matches each folder
- Descriptions ≤ 1024 chars (Codex limit)
- All 16 JSON files across the suite parse cleanly (4 marketplace + 12 plugin manifests)

## [3.6.0] - 2026-05-26

**Honest positioning across the suite: Claude Code + Cowork only. Removes the v3.3-v3.5 era claim of installing on 5 coding-agent surfaces.**

A May 2026 deep research pass (saved at `memory/antigravity-plugin-spec-may-2026.md` and `memory/codex-plugin-spec-may-2026.md`) confirmed that the OpenAI Codex / Cursor / GitHub Copilot CLI / Google Antigravity 2.0 manifests we shipped in the v3.3-v3.5 era marketplace releases (along with the v1.7/v1.8 SF + v3.11/v3.12 CF + v3.6/v3.7 DMP underlying plugin manifests) did not match the platforms' actual install specs:

- **Antigravity** uses `gemini-extension.json` at repo root — not `.antigravity/plugin.json` (the path we shipped). Google's reference repo (`gemini-cli-extensions/data-agent-kit-starter-pack`) and the `agy plugin import gemini` migrator both confirm this.
- **OpenAI Codex** uses the `.codex-plugin/plugin.json` path (that part was right), but the schema we hand-rolled was invented. The real schema is published at `developers.openai.com/codex/plugins/build`.
- **Cursor** plugin format we shipped was not a real Cursor manifest path.
- **GitHub Copilot CLI** auto-discovery of `.claude-plugin/plugin.json` was unverified.

Honest position from v3.6.0 onwards: **Claude Code (CLI + IDE extensions) + Anthropic Cowork.** Real OpenAI Codex / Cursor / GitHub Copilot CLI / Google Antigravity 2.0 support is on the roadmap with research complete — build deferred. This release is **minor (3.5.14 → 3.6.0)** because the visible positioning shift is user-facing, not a patch.

### Plugin version bumps (all coordinated honesty cleanup, zero functional change)

- `plugins[digital-marketing-pro].version`: 3.7.12 → **3.7.13**
- `plugins[contentforge].version`: 3.12.10 → **3.12.11**
- `plugins[socialforge].version`: 1.8.4 → **1.8.5**
- `metadata.version`: 3.5.14 → **3.6.0**

### Changed

- `metadata.description` — rewritten to advertise Claude Code (CLI + IDE extensions) + Anthropic Cowork only. Drops the "5 coding-agent surfaces" framing.
- Each plugin's `description` field — rewritten to drop the "Installs on 5 coding-agent surfaces" claim and the Codex / Cursor / Copilot CLI / Antigravity-specific feature claims. Current state (per-plugin honesty cleanup release content) reflected accurately.
- `README.md` — version badge bumped (3.5.14 → 3.6.0); plugin table refreshed (DMP 3.4.2 → 3.7.13, CF 3.10.0 → 3.12.11, SF 1.6.0 → 1.8.5) with current concise descriptions; new "v3.6.0: honest positioning" callout under the plugin table.

### Per-plugin cleanup releases (all ship same day)

- **digital-marketing-pro v3.7.13** — removed `.codex-plugin/`, `.cursor-plugin/`, `.antigravity/`, `docs/cross-platform-install.md`; plugin.json description + keywords + README + PR template + SECURITY + CHANGELOG updated; misleading keywords (`openai-codex`, `cursor-plugin`, `github-copilot`, `antigravity`) dropped.
- **contentforge v3.12.11** — same cleanup pattern (`.codex-plugin/`, `.cursor-plugin/`, `.antigravity/`, `docs/cross-platform-install.md` removed; same metadata + docs sweep).
- **socialforge v1.8.5** — same cleanup pattern; plus `SOCIALFORGE-COMPLETE-ENGINEERING-SPEC.md` install-surface lines fixed (Gemini image-generation references for Vertex AI Nano Banana Pro untouched — those are model references, not install claims).

### Not changed

- Zero changes to any plugin's `skills/`, `commands/`, `agents/`, `scripts/`, `hooks/hooks.json`, `.mcp.json`, `.mcp.json.connectors-reference`. All 3 plugins behave byte-identically in Claude Code + Cowork to v3.5.14.
- Marketplace structure, install command (`/plugin marketplace add indranilbanerjee/neels-plugins`), Cowork install path (Plugins UI panel), update procedure — all unchanged.
- Historical CHANGELOG entries for v3.3.0, v3.4.0, v3.5.x are intact below — they describe what was shipped at the time. v3.6.0 is the correction.

### Verified

- `marketplace.json` parses cleanly with metadata.version=3.6.0 and 3 plugins at 3.7.13 / 3.12.11 / 1.8.5.
- All 3 plugin `plugin.json` files parse cleanly.

## [3.5.14] - 2026-05-26

**ContentForge v3.12.10 — closes the three Cowork+Drive roadmap items + fixes `/plugin` scope error.**

v3.12.9 introduced Cowork+Drive routing for the final `.docx` but left three roadmap items. v3.12.10 ships all three: (1) brand profile read-back from Drive on session start (cf-style-guide Step 0); (2) cross-session checkpoint resume in Cowork (checkpoint-manager auto-marks files for Drive sync, output-manager uploads after each phase, resume command pulls from Drive first); (3) multi-team namespace isolation (cf-cowork-setup asks for Drive root folder name, different teams pick different names).

New `scripts/drive-sync-state.py` is the single source of truth for the local-side state (config, profile hash, per-run pending list). 15-test harness covers all state transitions plus checkpoint-manager integration. All pass.

Also fixed: `/plugin` slash command scope was wrongly documented as working in Cowork. Verified wrong via Indranil's live Cowork testing. `/plugin` works ONLY in Claude Code (CLI + IDE extension); in Cowork, plugin management is via the UI panel. README + MEMORY updated.

### Changed

- `plugins[contentforge].version`: 3.12.9 → 3.12.10
- `metadata.version`: 3.5.13 → 3.5.14

## [3.5.13] - 2026-05-26

**ContentForge v3.12.9 — Cowork becomes the recommended team environment, with Google Drive routing.**

User feedback during the v3.12.8 testing cycle was direct: marketing teams won't use Claude Code CLI; Cowork is the only Anthropic surface friendly enough for non-technical contributors. v3.12.8 told users to switch to local Claude Code as a workaround — which contradicts how teams actually want to work. v3.12.9 fixes this properly.

When ContentForge detects it's running in Cowork AND a Google Drive MCP is connected (Anthropic platform Settings → Integrations is the easiest path), the output-manager agent uploads the final `.docx` to `My Drive/ContentForge/<brand>/<type>/<YYYY-MM>/` instead of the ephemeral sandbox. Brand profiles also save to Drive (persist across sessions). New `/contentforge:cf-cowork-setup` skill is the one-shot wizard that verifies the environment, finds the Drive MCP, creates the canonical Drive folder layout, and stores config for future sessions.

README cross-platform section rewritten — Cowork+Drive is now the **first row, marked Recommended for teams**. Added a "How to pick" decision guide naming the three personas (marketing teams, solo developers, on-prem). The previous "Cowork = partial support, use local instead" framing is gone.

### Changed

- `plugins[contentforge].version`: 3.12.8 → 3.12.9
- `metadata.version`: 3.5.12 → 3.5.13

## [3.5.12] - 2026-05-26

**ContentForge v3.12.8 — live metadata in /contentforge:help + honest Cowork documentation.**

Two production findings from the v3.12.7 testing cycle:

1. `/contentforge:help` was showing `Version: 3.8.0` on a v3.12.7 install. Skill body had hardcoded version strings + asset counts that drifted out of sync every release. v3.12.8 introduces `scripts/plugin-metadata.py` (single source of truth, reads disk) and rewrites the help skill to call it. Nothing hardcoded anymore.

2. `.docx` files produced in Cowork landed in the Linux sandbox, not in the user's `~/Documents/ContentForge/`. The v3.12.3 dual-copy save doesn't fire in Cowork because the bash sandbox can't write to the Windows/Mac host. README falsely claimed "Full support" for Cowork. v3.12.8 honestly documents Cowork as **Partial Support** with specific limits enumerated, and ships a new `/contentforge:cf-environment` skill that surfaces a per-capability matrix at runtime.

### Changed

- `plugins[contentforge].version`: 3.12.7 → 3.12.8
- `metadata.version`: 3.5.11 → 3.5.12

## [3.5.11] - 2026-05-26

**ContentForge v3.12.7 — Drive MCP autodetect at brand-setup.**

Fixes a real bug from the v3.12.6 testing cycle: even when a user already had a Google Drive MCP configured (Anthropic platform integration, Pipedream / Composio / Zapier / Make Drive aggregator), `/contentforge:brand-setup` ignored it and walked them through the full service-account JSON setup as if no Drive existed. The two Drive code paths (service-account SDK vs MCP tool calls) had no glue.

CF v3.12.7 adds `scripts/detect-drive-mcp.py` (stdlib, probes both `.mcp.json` and the legacy credentials file) and a new **Step G.0** in `brand-setup.md` that runs the probe BEFORE the tracking-backend menu. If a Drive MCP is detected, brand-setup short-circuits to confirmation and skips the service-account flow entirely. Step E (Knowledge Vault verification) now documents two routes: MCP-tool-call route OR service-account-SDK route.

Also fixes 6 phantom slash command references in `brand-setup.md` that pointed to skills under the wrong namespace (`/contentforge:style-guide` instead of `/contentforge:cf-style-guide`, etc.) — users clicking these were getting "command not found" even though the skills existed.

### Changed

- `plugins[contentforge].version`: 3.12.6 → 3.12.7
- `metadata.version`: 3.5.10 → 3.5.11

## [3.5.10] - 2026-05-26

**DMP v3.7.12 — code hygiene pass.** Zero behavior change; refactors `connector-status.py` from 973 to 342 lines by importing `CONNECTOR_REGISTRY` and helpers from the v3.7.10 `_connector_registry.py` instead of duplicating them. Removes 4 unused imports across the suite. Adding a connector now means editing one file. All 44 DMP tests (27 resolver + 17 executor mock-HTTP-server) still pass.

### Changed

- `plugins[digital-marketing-pro].version`: 3.7.11 → 3.7.12
- `metadata.version`: 3.5.9 → 3.5.10

## [3.5.9] - 2026-05-26

**DMP v3.7.11 — Python-side HTTP executor closes the resolver loop.**

The v3.7.10 resolver returned manifests of "what would be sent." v3.7.11 ships `scripts/connector_executor.py` (stdlib `urllib.request`, no third-party deps) that actually fires those manifests against real APIs for **8 verified connectors**:

| Connector | Env var | Auth | Endpoint example |
|-----------|---------|------|---------------------|
| Slack | `SLACK_BOT_TOKEN` | `Authorization: Bearer xoxb-...` + body.ok post-check | `POST /api/chat.postMessage` |
| HubSpot | `HUBSPOT_PRIVATE_APP_TOKEN` | `Authorization: Bearer pat-...` | `GET /automation/v4/flows`, `POST /marketing/v3/campaigns` (201) |
| Klaviyo | `KLAVIYO_PRIVATE_KEY` | `Authorization: Klaviyo-API-Key ...` + revision 2026-04-15 | `GET /api/flows`, `PATCH /api/flows/{id}` (vnd.api+json) |
| SendGrid | `SENDGRID_API_KEY` | `Authorization: Bearer SG.xxx` | `POST /v3/mail/send` (202 success) |
| Brevo | `BREVO_API_KEY` | `api-key:` header (lowercase, NOT Bearer) | `POST /v3/smtp/email` |
| Customer.io | `CUSTOMERIO_APP_API_KEY` | `Authorization: Bearer` (App key only) | `POST /v1/send/email` |
| Mailchimp | `MAILCHIMP_API_KEY` | Basic auth, dc from key suffix | `GET /3.0/automations` |
| Ahrefs | `AHREFS_API_KEY` | `Authorization: Bearer` | `GET /v3/site-explorer/metrics` |

**25 OAuth-only connectors** (Google Ads, Meta, LinkedIn, TikTok, Twitter OAuth 1.0a, Gmail, Google Calendar, GSC, GA4, Salesforce, Zoho, Buffer, Hootsuite, Cision, Muckrack, etc.) return `execute_blocked_reason: "use MCP path"` with the manifest still returned — Python can't run OAuth flows from a script, so those route through Claude's MCP tools.

**Safety gates:** dry-run by default; write ops require `--execute --confirm`; missing env vars block with `setup_hint_credential`; unresolved `{VAR}` placeholders never fire; every executed call logs to `~/.claude-marketing/{brand}/executions/`.

**Test coverage:** 17 mock-HTTP-server tests in `_shared/dmp_executor_test_harness.py` (stdlib `http.server` in daemon thread — real send-and-receive, not shape inspection). Combined with v3.7.10's 27 resolver scenarios = **44/44 pass**.

New slash command: `/digital-marketing-pro:execute-action` (14 commands total). Plugin counts: 13 → 14 commands, 76 → 77 Python scripts.

### Changed

- `plugins[digital-marketing-pro].version`: 3.7.10 → 3.7.11
- `plugins[digital-marketing-pro].description` updated with the executor + 8-connector-verified matrix
- `metadata.version`: 3.5.8 → 3.5.9

## [3.5.8] - 2026-05-26

**DMP v3.7.10 — Connector-aware action resolver replaces 14 unconfigured-only action stubs.**

v3.7.5–v3.7.7 shipped 14 actions across 4 scripts (`performance-monitor`, `crm-sync`, `execution-tracker`, `seo-executor`) as honest-but-static stubs that always returned `status: stub_implementation` regardless of which connectors the user had configured. v3.7.10 introduces `scripts/connector_resolver.py` that probes live `.mcp.json` + env-var state on every call and resolves each action to one of three modes:

- **`real`** — runs end-to-end with no external API (`arm-watchdog` writes `~/.claude-marketing/{brand}/watchdogs/`)
- **`manifest_ready`** — a matching connector is configured; response includes the exact HTTP request manifest (method, URL, headers, body template, auth pattern) for the orchestrator (Claude via MCP) to execute. Write ops set `approval_required: true`.
- **`stub_unconfigured`** — no matching connector; response includes manual fallback PLUS copy-paste `.mcp.json` setup snippet, env-var list, and Cowork compatibility note.

New files in DMP: `scripts/_connector_registry.py` (33 connectors, 11 categories) + `scripts/connector_resolver.py` (ACTION_SPECS + manifest builders for 20+ APIs) + `scripts/action-doctor.py` + `commands/doctor.md` (the `/digital-marketing-pro:doctor` slash command) + `_shared/dmp_action_test_harness.py` (27 scenarios, all pass).

Cross-platform verified: no Windows-isms, ASCII output for cp1252 consoles, UTF-8 stdout reconfigure as defensive backstop, no `os.system` / `shell=True`.

### Changed

- `plugins[digital-marketing-pro].version`: 3.7.9 → 3.7.10
- `plugins[digital-marketing-pro].description` rewritten with 3-mode contract
- `metadata.version`: 3.5.7 → 3.5.8

## [3.5.7] - 2026-05-25

**Corrects an inaccuracy in the v3.5.6 README callout across the suite.**

v3.5.6 documented the `/plugin isn't available in this environment` gotcha but attributed it only to **claude.ai web chat**. User correction from Indranil after re-reviewing Shreea's screenshot: the chat was in the **Claude Desktop app** (the installed Anthropic chat client), not web. The correct rule is: `/plugin` slash commands are supported only in **Claude Code** (CLI / IDE at claude.com/code) and **Anthropic Cowork** — not in the standard Claude chat app, whether browser OR installed desktop. Both surfaces return the same error.

### Changed

- **digital-marketing-pro: 3.7.8 → 3.7.9** — README callout reworded.
- **contentforge: 3.12.5 → 3.12.6** — same.
- **socialforge: 1.8.3 → 1.8.4** — same.
- **marketplace `README.md`** — same correction, plus expanded the recovery framing so it's clear plugins ARE installed and skills DO work; only the management slash command is blocked.

## [3.5.6] - 2026-05-25

**README fix for the "claude.ai web" gotcha across the suite.** User-team report from Shreea via WhatsApp screenshot: `/plugin update contentforge@neels-plugins` in claude.ai web chat returns `"/plugin isn't available in this environment"`. The plugins ARE installed and their skills work, but `/plugin` slash commands are only supported in Claude Code CLI / Desktop / Cowork. Documented across all 4 READMEs (marketplace + 3 plugins) so the next user hitting this finds the recovery path immediately.

### Changed

- **digital-marketing-pro: 3.7.7 → 3.7.8** — README "If you see /plugin isn't available" callout in Updating section.
- **contentforge: 3.12.4 → 3.12.5** — same.
- **socialforge: 1.8.2 → 1.8.3** — same.
- **marketplace `README.md`** — same callout at the top of the Updating section, with explicit recovery paths: (1) **Plugins** UI button at bottom of web chat → **Manage plugins** → Remove + Add for re-pull, OR (2) switch to Claude Code CLI / Desktop / Cowork for management commands.

## [3.5.5] - 2026-05-25

**DMP v3.7.7 — resumable workflows + visible output folder + 4 more audit gaps fixed.**

### Changed

- **digital-marketing-pro: 3.7.6 → 3.7.7** — Direct fix for the user-team feedback that "dm pro also taking too long to process" (Shreea, v3.12.2 cycle). The headline 12-Part `/engagement` workflow now writes per-part checkpoints via the new `scripts/checkpoint-manager.py` so an interruption resumes from the next un-checkpointed part instead of losing 30+ minutes of work. Same for `campaign-plan`, `content-engine`, `seo-audit`, `competitor-analysis`, `campaign-audit`, `launch-campaign`. New `/digital-marketing-pro:resume` command. Plus dual-copy save via the new `scripts/output-publisher.py` — every artifact now lands in `~/Documents/DigitalMarketingPro/{brand}/{workflow}/{YYYY-MM}/` as well as the internal tracking copy. New `/digital-marketing-pro:output-folder` command. Mirrors the ContentForge v3.12.3 pattern. Also an audit pass that caught 4 more broken refs missed by v3.7.6 (2 missing actions + 2 broken slash refs + 2 broken file refs — all fixed; re-audit clean). Verified end-to-end with a 5-scenario simulation that runs in 5.8s.

## [3.5.4] - 2026-05-25

**DMP v3.7.6 wires the v3.7.5 skill surface to real script actions.**

### Changed

- **digital-marketing-pro: 3.7.5 → 3.7.6** — Audit pass mirroring the ContentForge v3.12.4 production-simulation fix. The 3 new skills shipped in v3.7.5 (`/validate-profile`, `/campaign-audit`, `/launch-campaign`) referenced 15 script actions that didn't exist in the underlying Python scripts and 2 missing flags on `connector-status.py`. v3.7.6 adds all of them: `inventory` / `automations` / `cadence` / `diagnostic` / `arm-watchdog` to `performance-monitor.py`, `audit-workflows` / `create-campaign` to `crm-sync.py`, `enable-automation` / `schedule-posts` / `notify-influencers` / `pr-send` / `internal-kickoff` to `execution-tracker.py`, plus `--probe-only` and `--no-secrets` flags to `connector-status.py`. Action handlers return structured `stub_implementation` contracts so the orchestrator has a clean response surface; `connector-status.py` flags are fully implemented (probe + recursive secret redaction). All 14 new invocations pass; all 71 DMP scripts still pass `--help`; `/validate-profile` end-to-end simulation passes.

## [3.5.3] - 2026-05-25

**CF v3.12.4 quality fix discovered via full production simulation.**

### Changed

- **contentforge: 3.12.3 → 3.12.4** — Fixes a heading-style quality bug found while running the full production simulation: H1/H2/H3 markdown headings rendered as plain bold text instead of using Word's `Heading 1/2/3` paragraph styles. Impact: no Navigation Pane, no auto-TOC, no PDF bookmarks, screen-reader accessibility regression. Fixed across `render_blocks()`, the 4 appendix headers, and the document title. Re-verified against 4 doc types (whitepaper, article, blog, research paper) — Title=1, H1=1, H2=10-16, H3=0-15 styles now properly applied.

## [3.5.2] - 2026-05-25

**DMP closes 3-skill audit gap; CF fixes 2 production bugs reported by beta users.**

### Changed

- **digital-marketing-pro: 3.7.4 → 3.7.5** — Built the 3 skills the v3.7.4 audit had previously mapped to existing-skill chains. `/validate-profile` (brand profile + connector health, no credential exposure), `/campaign-audit` (cross-channel current-state inventory with 4-tier triage), `/launch-campaign` (multi-channel 14-step launch orchestrator). Skill count 150 → 153.
- **contentforge: 3.12.2 → 3.12.3** — Fixes two production bugs from the beta-user feedback cycle:
  1. **Final `.docx` invisible to users.** Pipeline now writes to TWO locations: internal tracking (`~/.claude-marketing/<brand>/tracking/outputs/...`) AND user-visible (`~/Documents/ContentForge/<brand>/<type>/<YYYY-MM>/<slug>.docx`). The completion card surfaces the visible path prominently.
  2. **No way to resume an interrupted pipeline run.** New `scripts/checkpoint-manager.py` writes each phase output to disk; new `/contentforge:resume` command picks up from the last completed phase. New `/contentforge:output-folder` reveals the visible output folder in the OS file manager.
- **socialforge: 1.8.2** — unchanged (no new work this cycle).

### Quality

- Per-file content sweep: 188 SKILL.md + 43 agents + 69 reference docs clean (was 185 SKILL.md last cycle; the 3 net new are DMP's campaign-audit + validate-profile + launch-campaign).
- All 13 plugin.json + marketplace.json files valid JSON.
- DMP skill count corrected to 153 across README + docs + plugin.json description.
- CF script count 11 → 12 (added checkpoint-manager.py), command count 7 → 9 (added resume + output-folder).

## [3.5.1] - 2026-05-25

**Model curator + correctness sweep across the suite.** All three plugins bumped to add a shared model-selection infrastructure and a 13-finding correctness pass.

### Changed

- **digital-marketing-pro: 3.7.3 → 3.7.4** — model curator wired into `scripts/ai-visibility-checker.py` (replaces hardcoded deprecated `claude-sonnet-4-5-20250929` and stale `gpt-4o-mini`); 26 broken Gmail/Calendar/Drive MCP URLs replaced; 51 stale `/dm:X` slash refs rewritten to `/digital-marketing-pro:X`; DPDPA § 1.11 updated to 2025 Rules; 2 skill-name mismatches and 3 missing skill refs fixed; broken `contentauthenticity.org/community/cr-cli` URL replaced. See `digital-marketing-pro/CHANGELOG.md` for the full list.
- **contentforge: 3.12.1 → 3.12.2** — model curator added; Gmail/Calendar MCP URLs replaced; shorthand `/cf:X` slash refs canonicalised; broken `contentauthenticity.org/community/cr-cli` URL replaced. See `ContentForge/CHANGELOG.md`.
- **socialforge: 1.8.1 → 1.8.2** — model curator wired into `generate_image.py` / `edit_image.py` / `index_assets.py` / `generate_video.py` (replaces hardcoded deprecated `gemini-2.0-flash`, `gemini-2.0-flash-exp-image-generation`, and `veo-2.0-generate-001`); added `--model` / `--video-model` / `--list-models` flags everywhere; fixed broken `cloud.higgsfield.ai/api-keys` and `gmail/gcal/drive.mcp.claude.com` URLs; shorthand `/sf:X` slash refs canonicalised; fixed a pre-existing arg-order bug where `aspect_ratio` was passed as `duration` in the Kling call site. See `SocialForge/CHANGELOG.md`.
- **Top-level description** updated to mention the shared model curator (`scripts/model_registry.json` + `resolve_model.py`).

### Quality

- All 4 manifests for each plugin (`.claude-plugin`, `.codex-plugin`, `.cursor-plugin`, `.antigravity`) bumped consistently.
- Per-plugin `docs/MODEL-CURATOR.md` added documenting alias map, deprecation auto-fall-forward, and the `refresh_models.py` drift workflow.
- 102 of 103 Python scripts pass `--help` smoke test (1 timeout from pre-existing pip auto-install behaviour).
- 185 SKILL.md + 43 agents + 69 reference docs swept clean of deprecated model ids, dead URLs, shorthand slash refs, and hardcoded user paths.

## [3.5.0] - 2026-05-24

**Suite parity + community standards.** Brought ContentForge and SocialForge to digital-marketing-pro's baseline:

- All three plugins now ship `CODE_OF_CONDUCT.md`, `SECURITY.md`, `.github/PULL_REQUEST_TEMPLATE.md`, and `.github/ISSUE_TEMPLATE/` files.
- Star History charts added to all three READMEs.
- Plugin descriptions and `plugin.json` keywords rewritten/expanded for marketplace discoverability.
- GitHub repo metadata refreshed via gh CLI (homepage → indranil.in, Discussions enabled, SEO topics added on all three repos).
- digital-marketing-pro v3.7.3, ContentForge v3.12.1, SocialForge v1.8.1.

## [3.4.x] - 2026-05-24

digital-marketing-pro 3.7.1 README rewrite for organic SEO + indranil.in branding; stale-count sweep across docs; GitHub topics refreshed.

## [3.3.0] - 2026-05-24

DMP 3.7.0 / CF 3.12.0 / SF 1.8.0 — 5-platform install matrix (Claude Code + Codex + Cursor + Copilot CLI + Antigravity experimental).

## [2.7.2] - 2026-05-03

### Changed — SocialForge Count Sync (19 cmds → 25, 18 scripts → 19)

The SocialForge entry in the marketplace catalog and the marketplace README plugin table carried stale counts that pre-dated the v1.4 era cleanup which finalized SocialForge at 25 commands and 19 scripts. The plugin itself was correctly tagged v1.5.1 and shipped with the right files; only the catalog descriptions were out of date.

This release updates:
- `.claude-plugin/marketplace.json` socialforge description: "19 commands ... 18 scripts" → "25 commands ... 19 scripts"
- `README.md` plugin table for socialforge: same correction
- `README.md` version badge: 2.7.1 → 2.7.2
- Marketplace metadata version: 2.7.1 → 2.7.2

In parallel, the SocialForge plugin's own README (`socialforge/README.md`) was updated to match: the header was still showing **Version: 1.4.0** with `4 hooks` listed in the Architecture section despite the plugin being v1.5.1 since the v1.5.0 hook removal. The cross-reference to Digital Marketing Pro in SocialForge's "Neelverse Marketing Suite" section also still claimed "141 skills" — corrected to 149. ContentForge's same cross-reference was also corrected.

No plugin version changes. Pure metadata correction across the marketplace + plugin READMEs to bring catalog text in sync with what is actually shipping.

---

## [2.7.1] - 2026-05-03

### Changed — DMP Skill-Count Sync (147 → 149)

Description correction. The DMP v3.2.0 release added 2 new skills (`/dm:check` and `/dm:status`) on top of the 147 that existed at v3.1.x, bringing the total to 149. The marketplace metadata + plugin table description in v2.7.0 referenced the pre-v3.2 count of 147 skills.

This release updates:
- `.claude-plugin/marketplace.json` digital-marketing-pro description: "147 skills" → "149 skills (141 atomic + 6 v3.0 methodology + 2 v3.2 quality-and-status)"; also surfaces "10 top commands"
- `README.md` plugin table for digital-marketing-pro: same correction
- `README.md` version badge: 2.7.0 → 2.7.1
- Marketplace metadata version: 2.7.0 → 2.7.1

No plugin version changes. Pure metadata correction. The DMP plugin itself is still at 3.2.0 (this fix happens in the marketplace catalog only).

#### Why the count drifted

DMP v3.2.0 was released as `feat(v3.2.0): close v3.1 hook-removal gaps with explicit replacements` and bumped DMP plugin version to 3.2.0 with the correct internal count. The marketplace metadata was bumped to 2.7.0 the same day but in a separate commit window where the description text was carried forward from the v3.1.1 era when DMP had 147 skills. The DMP plugin's own README already shows 149 (corrected in DMP commit `a4a546c` "docs: update stale skill/script/command counts across all v3.2 docs"). This release brings the marketplace catalog back in sync.

---

## [3.0.0] - 2026-05-12

### Fixed — ContentForge v3.9.4: real pipeline orchestration + real .docx output (CRITICAL)

Empirical pipeline run on a test brand surfaced two architectural gaps in ContentForge that made the plugin appear to work without actually doing the work. Bumped marketplace to v3.0.0 to signal this is a meaningful behavior change for ContentForge users.

- **contentforge v3.9.3 → v3.9.4** — fixes pipeline orchestration (SKILL.md now explicitly tells Claude to dispatch each phase via the `Task` tool with the phase's `subagent_type`; previously the description-only spec let Claude collapse the 11-phase pipeline into a single inference pass that skipped real research / fact-checking / humanizer 29-pattern catalog / reviewer scoring) and ships a real `scripts/generate-docx.py` (auto-installs python-docx; produces a Microsoft Word file with title page, full body, and three appendices: SEO Scorecard / Quality Scorecard / Production Details). Phase 8 output-manager now invokes the script as the canonical execution path. Verification is empirical: a successful run produces `pipeline-run.json` (proves phase tracker calls fired), the `.docx` file (proves output-manager actually ran), and `[PHASE-AUDIT]` lines for every phase.

### Updated
- Marketplace metadata version bumped to 3.0.0
- contentforge bumped to v3.9.4

---

## [2.9.0] - 2026-05-09

### Fixed — Slash Command Namespace Consistency Across All Plugins

After the v2.8.0 manifest install fix landed, an audit found that all three plugins inconsistently used short slash command shortcuts (`/cf:`, `/dm:`, `/sf:`) in some docs and runtime files. Claude Code auto-namespaces plugin commands as `/<plugin-name>:<command>` based on the plugin's `name` field, so the canonical forms are `/contentforge:`, `/digital-marketing-pro:`, and `/socialforge:`. Whether the short forms work depends on undocumented namespace strictness in Claude Code; the long forms are guaranteed to work per the documented spec.

#### Coordinated patch release

- **digital-marketing-pro v3.2.1 → v3.2.2** — swept ~600 `/dm:` references across ~50 files (README, getting-started, TESTING-GUIDE, engagement-methodology, multi-brand-guide, brand-guidelines, architecture, v3.2-opt-ins, all 6 agent files, all 149 skill SKILL.md files, command files, and CHANGELOG)
- **contentforge v3.9.2 → v3.9.3** — swept ~300 `/cf:` references across ~30 files (README, USER-GUIDE, TESTING-GUIDE, UPGRADE-GUIDE, CONNECTORS, CHANGELOG, all 13 agent files, all 19 skill SKILL.md files, all 7 command files, eval JSON files, config files)
- **socialforge v1.5.2 → v1.5.3** — swept ~200 `/sf:` references across ~30 files (README, USER-GUIDE, TESTING-GUIDE, OPERATIONS, CONNECTORS, CHANGELOG, all 5 agent files, all 15 skill SKILL.md files, all 25 command files, hooks-reference.example.json, references/troubleshooting.md)

Skill filenames preserved in all three plugins — skill names like `cf-help`, `cf-style-guide`, `cf-publish` are skill identifiers (used by the Skill tool), not slash command names. They appear in slash form as `/contentforge:cf-help` etc.

#### Why this matters at runtime

Agent files in all three plugins emit slash command recommendations during execution (e.g., ContentForge's Phase 7 reviewer agent recommends `/contentforge:audit` for low-scoring drafts; DMP's content-creator agent recommends `/digital-marketing-pro:check` after draft acceptance). Before this release, agents were emitting commands with the short prefixes that may not match Claude Code's auto-namespace. After this release, agents emit the canonical form that's guaranteed to fire correctly.

#### What users should do

For users hitting any "command not found" issue with shortcuts: `claude plugin update <plugin>@neels-plugins` to pick up the new version with consistent namespace usage.

If `/cf:`, `/dm:`, `/sf:` shortcuts work in your environment they'll continue to work; this just makes the docs match the documented Claude Code namespace pattern so users have one consistent form to copy from any doc.

### Updated
- Marketplace metadata version bumped to 2.9.0
- All 3 plugin entries bumped to their patch versions
- Marketplace metadata description notes canonical slash command syntax

---

## [2.8.0] - 2026-05-03

### Fixed — Plugin Manifest Install Format Across All Three Plugins (CRITICAL)

Users reported `claude plugins install` failing with "the manifest's `repository` field is an object when Claude Code expects a string." Diagnosis confirmed two issues introduced by the v2.5–v2.7 manifest-hardening sweep:

1. **`repository` shipped as npm-shorthand object** (`{type: "git", url: "..."}`) instead of the string URL form Claude Code's plugin schema requires.
2. **`$schema` field**: although `$schema` is a standard JSON convention for editor validation, Claude Code's plugin schema parser rejects unknown top-level keys.

Both issues affected every plugin in the marketplace — anyone trying a fresh install since v2.5.0 hit the error. Workaround in the wild was to clone, patch, and install via local marketplace; this release removes the need for that.

#### Coordinated patch release across all three plugins

- **digital-marketing-pro v3.2.0 → v3.2.1** — manifest fix
- **contentforge v3.9.1 → v3.9.2** — manifest fix
- **socialforge v1.5.1 → v1.5.2** — manifest fix
- **marketplace v2.7.2 → v2.8.0** — manifest fix in marketplace.json + version refs updated to all three patches

#### What users need to do

For users hitting the install error: `claude plugin marketplace update neels-plugins` then re-attempt install.

For existing installs: `claude plugin update <plugin>@neels-plugins` to pick up the patched manifest.

For users who applied the local-marketplace workaround: switch back to the upstream marketplace install once you confirm the fix landed.

### Updated
- Marketplace metadata version bumped to 2.8.0
- All 3 plugin entries bumped to their patch versions

---

## [2.7.0] - 2026-05-03

### Changed — Documentation Sync + DMP v3.2.0 Bump

Sweep to bring marketplace metadata + plugin home pages back in sync after the rapid v3.9.x ContentForge / v3.1.x DMP / v1.5.x SocialForge releases of the same day.

#### digital-marketing-pro v3.1.1 → v3.2.0

DMP v3.2.0 closes the gaps left by v3.1's hook-removal:
- New `/dm:check` command — explicit pre-publish gate replacing the global `PreToolUse` hook (no more drive-by checks on every Write/Edit, but still an opt-in safety net before publishing)
- New `/dm:status` command — richer on-demand brand snapshot replacing the global `SessionStart` banner
- Embedded mandatory hallucination check inside content-creator, email-specialist, social-media-manager, pr-outreach agents (in-context, not global)
- Opt-in `auto_save_insights` brand flag for ambient learning capture (off by default)
- Documented hook re-enable pattern at the user's own settings level (do NOT bring back the `PreToolUse mcp_.*` matcher — it intercepts every MCP call from every plugin)

#### Marketplace README sync

- Plugin table updated: DMP 3.1.0 → 3.2.0 with new v3.2 features summary; SocialForge 1.5.0 → 1.5.1 with manifest hardening note
- Version badge bumped to 2.7.0
- ContentForge entry already current (3.9.1)

#### ContentForge README sync (v3.9.1)

ContentForge's README was stuck at v3.8.0 in its header even after the v3.9.0 humanizer overhaul + v3.9.1 Cowork aggregators were shipped. README now correctly shows v3.9.1 with a full "What's New in v3.9.x" section.

#### SocialForge README sync (v1.5.1)

SocialForge's "Current Release" section was stuck at v1.4.0 even after v1.5.0 hook removal + v1.5.1 manifest hardening. README now correctly shows v1.5.1.

### Updated
- Marketplace metadata version bumped to 2.7.0
- digital-marketing-pro bumped to v3.2.0

---

## [2.6.0] - 2026-05-03

### Added — Cowork-Compatible Connectors Across All Three Plugins

Cross-plugin sweep applying the v2.5.0 ContentForge pattern (`.mcp.json.connectors-reference` with HTTP MCPs + aggregator paths for stdio-only services) to the other two plugins, plus manifest hardening.

#### digital-marketing-pro v3.1.0 → v3.1.1

Adds [.mcp.json.connectors-reference](https://github.com/indranilbanerjee/digital-marketing-pro/blob/main/.mcp.json.connectors-reference) — sectioned catalog of 25+ HTTP MCPs:
- First-party marketing MCPs already in active `.mcp.json`: HubSpot, Stripe, Klaviyo, Amplitude, Ahrefs, Similarweb
- Collaboration/publishing: Notion, Slack, Asana, Webflow, Canva, Figma, Gmail, Google Calendar
- **Aggregator MCPs for Cowork** — Pipedream entries for Google Analytics, Google Search Console, Google Ads, Google Sheets, Google Drive, Meta Marketing, Mailchimp, LinkedIn, Salesforce, plus generic templates covering Pipedream's 1000+ services. Composio, Zapier, Make.com as alternatives. This is the critical addition — `.mcp.json.example` ships ~60 stdio/npx MCPs that don't work in Cowork; the new catalog gives Cowork users a documented HTTP path for every category.
- Image/video: fal-ai, Replicate

#### socialforge v1.5.0 → v1.5.1

Plugin manifest hardened to parity with DMP and ContentForge: added `$schema`, `homepage`, `repository.url`, `license`, `author.url`, and a 14-tag `keywords` array. SocialForge does not need an aggregator catalog — all 10 of its connectors are HTTP and Cowork-compatible already.

### Updated
- Marketplace metadata version bumped to 2.6.0
- digital-marketing-pro bumped to v3.1.1
- socialforge bumped to v1.5.1

---

## [2.5.0] - 2026-05-03

### Added — Compliance, Hygiene, Cowork-Compatible Aggregators

Audit of the marketplace surfaced documentation drift and missing compliance-friendly metadata. This release brings everything in sync with the actual plugin states and the Anthropic Software Directory Policy.

#### contentforge updated to v3.9.1

ContentForge v3.9.1 ships Cowork-compatible aggregator MCPs for services that have no first-party HTTP MCP — specifically Google Sheets and Google Drive. The new connector reference catalog includes:
- Pipedream MCPs (Google Sheets, Google Drive, plus a generic 1000+ service template)
- Composio MCPs (Google Sheets + 500+ generic apps)
- Zapier MCP (single endpoint, 8000+ integrations)
- Make.com MCP (template URL with zone + token substitution)

Plus full `_auth` notes on every catalog entry and explicit Cowork compatibility statements. ContentForge's plugin.json now carries `$schema`, `homepage`, `repository`, `license`, `keywords`, and `author.url` fields that were previously missing.

#### Marketplace metadata hardening

- Added LICENSE file (MIT) — the README already claimed MIT but no LICENSE existed.
- README rewrites: badges updated from stale v1.23.0 to current v2.5.0; plugin table updated from stale v2.7.0/v3.8.0/v1.3.0 to current v3.1.0/v3.9.1/v1.5.0; added a Platform Compatibility section explicitly mapping which features work in Claude Code CLI vs Anthropic Cowork; added a Compliance section documenting alignment with the Anthropic Software Directory Policy; added a Plugin Coexistence Pattern section documenting the zero-global-hooks + opt-in-MCPs convention all three plugins follow.
- marketplace.json gained `$schema`, `metadata.homepage`, `metadata.license`, `metadata.keywords`, and `owner.url` fields; each plugin entry gained per-plugin `homepage` and `license` fields.

#### Compliance posture (Anthropic Software Directory Policy)

All three plugins reviewed against the policy:
- No financial transaction processing ✓
- No advertising or ad-serving ✓
- No circumvention of safety guardrails ✓
- AI-generated images (where supported) require explicit user approval and are produced in a clear marketing-content context ✓
- All MCP connectors use OAuth 2.0 or API-key auth via the connector provider's official endpoint ✓

### Updated
- Marketplace metadata version bumped to 2.5.0
- contentforge bumped to v3.9.1

---

## [2.4.0] - 2026-05-03

### Changed — Multi-Plugin Coexistence Sweep

The same global-hook issue that prompted contentforge v3.9.0 earlier today affected the other two marketing plugins. Both fixed in matching releases.

- **digital-marketing-pro** updated from v2.7.0 to v3.1.0 — combines the v3.0.0 release (12-Part Engagement Methodology, Four Core Documents, Two-Views Model, Decision Matrix, Living Project Instruction File on top of 25 agents + 141 skills) with v3.1.0 hook hygiene (removed the `PreToolUse mcp_.*` matcher that was gating every MCP call from every installed plugin through DMP's brand-compliance prompt — the most acute multi-plugin-coexistence issue in the marketing suite).
- **socialforge** updated from v1.4.0 to v1.5.0 — removed all 4 global hooks (SessionStart credential banner, PreToolUse Write/Edit compliance check, SubagentStart brand-context injection, Stop image-approval verification). Credential status now via `/sf:status` on demand instead of every-Claude-Code-launch banner.

### Background

Audit confirmed via current Claude Code docs (May 2026) that plugin hooks fire globally on every operation regardless of working directory. There is no per-directory or per-project scoping. Plugins that registered SessionStart/PreToolUse/Stop hooks were imposing latency, token cost, and noise on every Claude Code session in every project — even unrelated ones — until removed. All three marketing plugins now ship with empty `hooks/hooks.json` and preserve their prior config in `hooks/hooks-reference.example.json` for users who specifically want a behavior back.

### Updated
- Marketplace metadata version bumped to 2.4.0

---

## [2.3.0] - 2026-05-03

### Changed
- **contentforge** updated from v3.8.0 to v3.9.0 — world-class humanizer + multi-plugin coexistence fixes
  - **Humanizer (Phase 6.5):** new 29-pattern AI-detection catalog organized into 5 buckets (content, language/grammar, style, communication, filler/hedging) adapted from Wikipedia: Signs of AI writing (CC BY-SA, WikiProject AI Cleanup) and structured after blader/humanizer (MIT). Adds copula avoidance, em dash overuse, rule of three, false ranges, signposting, persuasive authority tropes, fragmented headers, and ~15 other patterns the prior catalog was missing.
  - **New Step 7.5 self-critique meta-pass:** the model asks itself "what makes this still obviously AI?", lists tells, makes surgical edits, optionally injects soul (opinions, mixed feelings, first-person, intentional rhythm). Single highest-leverage technique adopted from blader.
  - **New Step 0.1 voice calibration:** when brand profile includes a `writing_sample` field, analyzes sentence length pattern, word choice level, punctuation habits, and verbal tics, then matches them. Replaces generic personality archetype with real human fingerprint.
  - **Em dash advice corrected** from 2-3 per 500 words (recommended) to 1-2 per 500 words MAX (em dash overuse is a documented AI tell).
  - **Multi-plugin coexistence:** removed all 4 global hooks (SessionStart, PreToolUse Write/Edit, SubagentStart, Stop) that previously fired on EVERY operation in EVERY project regardless of working directory. Their work already lives at the right architectural layer (Phase 7 reviewer agent + per-agent rules + Quality Gate). Prior config preserved as reference.
  - **MCP servers now opt-in:** `.mcp.json` ships empty; the 9-server catalog (Notion, Canva, Webflow, Slack, Gmail, GCal, Figma, fal-ai, Replicate) lives in `.mcp.json.connectors-reference`. Activate via existing `cf-connect` skill or `/contentforge:cf-add-integration`.

### Updated
- Marketplace metadata version bumped to 2.3.0

---

## [1.22.0] - 2026-03-31

### Changed
- **socialforge** updated from v1.2.0 to v1.3.0
  - Persistent storage via ${CLAUDE_PLUGIN_DATA} across all 11 scripts
  - Google Drive asset source support (Cowork platform integration + Claude Code local)
  - Cloudinary HTTP MCP (10th connector, professional DAM)
  - 10 HTTP connectors total, all Cowork+Claude Code compatible

### Updated
- Marketplace metadata version bumped to 1.22.0

---

## [1.21.0] - 2026-03-31

### Changed
- **socialforge** updated from v1.1.0 to v1.2.0 — 100% spec coverage achieved
  - Video: Veo 3.1 + routing + SRT subtitles
  - Compositing: edge feathering + color temp matching + reflection
  - Copy: Instagram first-comment + bilingual + campaign hashtags
  - Compliance: forbidden content types
  - Carousel: PDF assembly
  - Matching: same-week freshness penalty

### Updated
- Marketplace metadata version bumped to 1.21.0

---

## [1.20.0] - 2026-03-31

### Changed
- **socialforge** updated from v1.0.1 to v1.1.0
  - Gemini model fixes + ref image limit raised to 14
  - Brand manager expanded (languages, hashtags, illustration style, image rules)
  - Compositing: drop shadow generation
  - LinkedIn fold_at awareness, compliance disclaimers + image rules

### Updated
- Marketplace metadata version bumped to 1.20.0

---

## [1.19.0] - 2026-03-31

### Changed
- **socialforge** updated from v1.0.0 to v1.0.1
  - Complete documentation suite: USER-GUIDE, TESTING-GUIDE, CONNECTORS, CONTRIBUTING, LICENSE, .mcp.json.example
  - README fixed with correct version and documentation links

### Updated
- Marketplace metadata version bumped to 1.19.0

---

## [1.18.0] - 2026-03-31

### Added
- **socialforge** v1.0.0 — NEW PLUGIN: Agency-grade social media calendar automation with asset-first compositing. 14 skills, 17 scripts, 5 agents, 18 commands, 8 carousel templates, 9 HTTP connectors, 11 reference docs. 4 creative modes, multi-brand, multi-tier approval, compliance checking.

### Updated
- Marketplace now has 3 plugins (was 2)
- Marketplace metadata version bumped to 1.18.0

---

## [1.17.0] - 2026-03-31

### Changed
- **digital-marketing-pro** updated from v2.6.0 to v2.7.0
  - All 141 skill descriptions trimmed to <130 chars (skill discovery budget optimization)
  - maxTurns added to all 25 agents (runaway execution prevention)
  - launch-plan protected with disable-model-invocation (18 total)
  - SessionStart timeout wrapper on setup.py
  - 169 files changed, zero feature changes

### Updated
- Marketplace metadata version bumped to 1.17.0

---

## [1.16.0] - 2026-03-31

### Changed
- **contentforge** updated from v3.7.1 to v3.8.0
  - Agent compression: 11,503 → 4,957 lines (-57%). ALL quality gates and logic preserved.
  - maxTurns on all 13 agents (prevents runaway execution)
  - Skill descriptions trimmed to <130 chars (fits discovery budget)
  - 4 more execution skills protected with disable-model-invocation
  - 31 files changed, 7,620 lines removed, ~20,000 tokens saved per pipeline run

### Updated
- Marketplace metadata version bumped to 1.16.0

---

## [1.15.0] - 2026-03-31

### Changed
- **contentforge** updated from v3.7.0 to v3.7.1
  - User guidance overhaul: Quick Start in SessionStart, progressive brand setup, expanded troubleshooting
  - Phase progress indicators in agents 01, 03, 07 with ETAs and conditional post-decision updates
  - Token tracking reframed as Pipeline Complexity metrics (words, sources, loops — not token estimates)

### Updated
- Marketplace metadata version bumped to 1.15.0

---

## [1.14.0] - 2026-03-31

### Changed
- **contentforge** updated from v3.6.0 to v3.7.0
  - Title curation overhaul: SERP reconnaissance, content-type-specific angles, brand personality adaptation, guardrails validation, 60-char SERP limit, anti-clickbait
  - Pre-flight brand validation: completeness check before pipeline, regulated industry guardrails enforcement
  - Phase 3 + Phase 5: empty guardrails now report "SKIPPED" with scoring penalty instead of false "zero violations"
  - Scoring fixes: GEO as SEO sub-score, industry threshold overrides, dimension minimums, rounding precision
  - Tracking: per-phase timing columns, token estimates, guardrails status, pipeline performance in output
  - Brand template: visual_identity, content_pillars, competitor_analysis fields
  - Brand setup: 4 new steps (audience personas, competitors, pillars, visual identity)
  - 3 new evals (6 total), 16 files changed, 31 audit findings addressed

### Updated
- Marketplace metadata version bumped to 1.14.0

---

## [1.13.0] - 2026-03-31

### Changed
- **contentforge** updated from v3.5.1 to v3.6.0
  - Optional AI image generation via fal.ai (HTTP) and Replicate (HTTP) — works in both Cowork and Claude Code
  - 3 additional npx image gen servers: Stability AI, nanobanana (Gemini), mcp-imagenate (multi-provider)
  - Phase 3.5 Visual Asset Annotator: user opt-in, feature/contextual/diagram generation, approval flow
  - Phase 6 SEO: feature image og:image meta tag awareness
  - Phase 8 Output: AI image embedding with attribution
  - Phase 10 Social: Canva MCP social graphics generation
  - effort frontmatter on all 16 skills
  - SubagentStart hook (brand injection) and Stop hook (quality gate)
  - ${CLAUDE_PLUGIN_DATA} persistent storage with legacy fallback
  - 29 files changed, 9 HTTP connectors (was 7), 4 hooks (was 2)

### Updated
- Marketplace metadata version bumped to 1.13.0

---

## [1.12.0] - 2026-03-30

### Changed
- **contentforge** updated from v3.5.0 to v3.5.1
  - Mandatory title curation step before pipeline starts — generates 4-5 SEO-optimized title options, user selects before Phase 1 Research begins
  - Pipeline no longer auto-selects titles from topics
  - Updated: create-content command, contentforge skill, Phase 1 agent, README pipeline diagram

### Updated
- Marketplace metadata version bumped to 1.12.0

---

## [1.11.0] - 2026-03-30

### Changed
- **digital-marketing-pro** updated from v2.5.1 to v2.6.0
  - 6 new SEO sub-skills: programmatic-seo, competitor-pages, image-seo-audit, page-seo-analysis, sitemap-manager, seo-plan
  - schema-generator.py expanded from 9 to 18 types with deprecation warnings (HowTo, FAQPage)
  - 2 new reference files: schema-templates.json (12 JSON-LD templates), google-seo-reference.md (E-E-A-T, CWV, spam policies)
  - seo-specialist agent updated with all new skills and reference files
  - DataForSEO MCP integration added (live SERP data, keyword research, backlinks, 9 API modules)
  - All new skills include user-invocable: true and argument-hint per convention
  - Counts: 141 skills, 148 reference files, 68 npx integrations

### Updated
- Marketplace metadata version bumped to 1.11.0

---

## [1.8.0] - 2026-03-04

### Changed
- **contentforge** updated from v3.3.0 to v3.4.0
  - 10 industry knowledge packs for subject matter expertise (pharma, BFSI, healthcare, technology, B2B SaaS, legal, eCommerce, consumer goods, real estate, education)
  - Brand-setup Step F: auto-generated brand key files from website analysis
  - Phase 3 SME Calibration via industry knowledge packs
  - Phase 4 domain-specific validation (terminology, regulatory, evidence standards)
  - Pipeline documentation corrected to 10-phase (Phase 3.5 Visual Asset Annotator)
  - Version alignment across all files (plugin.json, hooks.json, README)

### Updated
- Marketplace metadata version bumped to 1.8.0

---

## [1.7.0] - 2026-03-03

### Changed

- Updated contentforge to v3.3.0:
  - **v3.2.0**: New Phase 3.5 Visual Asset Annotator agent (13 agents total) — auto-generates matplotlib data charts from verified statistics, creates structured `<!-- VISUAL: ... -->` and `<!-- INTERNAL-LINK: ... -->` markers, embeds charts in .docx with TODO boxes for human-action visuals
  - **v3.3.0**: Google Sheets tracking + Google Drive delivery via Python scripts with service account — `sheets-tracker.py` (init, add-row, get-pending, update-row, mark-complete) and `drive-uploader.py` (upload, ensure-folders, upload-assets with Brand/Type/Year/Month hierarchy)
  - **Audit fixes**: requirement_id collision prevention, query injection fix for apostrophe brand names, priority validation, error checking between script calls
- Updated marketplace.json and README.md with current plugin versions and descriptions

---

## [1.6.0] - 2026-02-26

### Changed

- Updated digital-marketing-pro to v2.5.0 — adds 7 command files visible in Customize panel (brand-setup, campaign-plan, seo-audit, content-engine, performance-report, competitor-analysis, email-sequence)
- Updated contentforge to v3.1.0 — adds 7 command files visible in Customize panel (create-content, content-brief, social-adapt, publish, translate, brand-setup, audit-content), new `/cf:help` and `/cf:add-integration` skills
- Updated marketplace.json and README.md with current plugin versions and descriptions

---

## [1.5.0] - 2026-02-25

### Changed

- Updated contentforge to v3.0.0 — Complete modernization: 14 new skills, 2 new agents (Social Adapter, Translator), 4 agent upgrades (Output Manager, SEO Optimizer, Humanizer, Reviewer), connector infrastructure, comprehensive user guide
- Updated marketplace descriptions and version references in README.md

---

## [1.4.0] - 2026-02-25

### Changed

- Updated digital-marketing-pro to v2.4.0 — adds connector discovery and onboarding skills (`/dm:integrations`, `/dm:connect`)

## [1.3.0] - 2026-02-25

### Fixed — SSH Host Key Verification Failure in Cowork VM

**Root cause found in Claude debug logs** (`C:\Users\indra\AppData\Roaming\Claude\logs\main.log`):

```
✘ Failed to install plugin "digital-marketing-pro@neels-plugins":
  Failed to clone repository: Host key verification failed.
  fatal: Could not read from remote repository.
```

The Cowork VM doesn't have GitHub's SSH host key in `known_hosts`. When plugins use `"source": "github"`, the VM tries to `git clone` via SSH and fails because it can't verify GitHub's identity.

Anthropic's Marketing plugin installs fine because it uses relative path sources within the same marketplace repo — no git clone needed.

**Fix:** Changed both plugin sources from `"source": "github"` to `"source": "url"` with explicit HTTPS URLs. This forces HTTPS cloning which doesn't require SSH host key verification.

```json
// Before (fails — uses SSH)
"source": { "source": "github", "repo": "indranilbanerjee/digital-marketing-pro" }

// After (works — uses HTTPS)
"source": { "source": "url", "url": "https://github.com/indranilbanerjee/digital-marketing-pro.git" }
```

## [1.2.0] - 2026-02-25

### Fixed — Marketplace Schema & Agent Registration

**Root cause investigation of persistent installation failures:**

Three separate issues identified:

1. **marketplace.json structure wrong** — `version` and `description` were at top level instead of under documented `metadata` object. `$schema` referenced a non-existent URL (returns 404). Undocumented top-level fields may cause silent validation failure in Claude Code's strict schema validator.

2. **2 DM Pro agents missing YAML frontmatter** — `localization-specialist.md` and `quality-assurance.md` had no `---` frontmatter block. Without frontmatter, agent registration fails, potentially causing installation rollback.

3. **Cowork VM EXDEV bug (platform-level)** — [Issue #25444](https://github.com/anthropics/claude-code/issues/25444): Cowork's VM tries `fs.rename()` across different filesystem mounts during plugin installation, failing with EXDEV. Affects ALL third-party marketplace plugins. Not fixable from plugin side.

**Fixes applied:**
- Restructured marketplace.json: moved `version`/`description` into `metadata` object, removed `$schema`, removed `email` from owner
- digital-marketing-pro 2.3.0 → 2.3.1: added YAML frontmatter to 2 agents
- Marketplace version 1.1.0 → 1.2.0

## [1.1.0] - 2026-02-25

### Changed — HTTP Connector Architecture

Both plugins rebuilt to follow Anthropic's official plugin pattern with HTTP-only MCP connectors.

**digital-marketing-pro 2.2.1 → 2.3.0:**
- New `.mcp.json` with 14 HTTP connectors (Slack, Canva, Figma, HubSpot, Amplitude, Notion, Ahrefs, Similarweb, Klaviyo, Google Calendar, Gmail, Stripe, Asana, Webflow)
- New `CONNECTORS.md` with 12 connector categories
- Minimal `plugin.json` (4 fields, matching Anthropic's format)
- Script path resolution: setup.py now outputs plugin root at session start
- `.mcp.json.example` preserved for Claude Code users wanting full 67-server npx config

**contentforge 2.0.2 → 2.1.0:**
- New `.mcp.json` with 6 HTTP connectors (Notion, Canva, Webflow, Slack, Gmail, Google Calendar)
- New `CONNECTORS.md` with connector categories
- Minimal `plugin.json` (4 fields)
- Agent names normalized to kebab-case for proper Cowork routing
- Removed non-standard `skill_type` field from skill frontmatter
- `.mcp.json.example` preserved for Google Sheets/Drive (npx only)

### Marketplace

- Simplified plugin descriptions to match Anthropic's concise style
- Removed `homepage`, `repository`, `email` from plugin entries
- Marketplace version 1.0.4 → 1.1.0

## [1.0.4] - 2026-02-24

### Updated

**Plugin version bumps reflecting bug fix releases:**
- digital-marketing-pro: 2.2.0 → **2.2.1** — Fixed CLI argument mismatches in 8 SKILL.md files, removed undefined `${CLAUDE_PLUGIN_ROOT}` from 53 files, fixed content-scorer.py and hallucination-detector.py bugs, simplified hooks.json
- contentforge: 2.0.1 → **2.0.2** — Added YAML frontmatter to all 10 agents for Cowork routing, replaced 5 invented MCP tool names in Output Manager with adaptive approach

### Fixed
- ContentForge description: "9-phase autonomous pipeline" → "10-agent autonomous pipeline" (was undercounting Agent 06.5 Humanizer)

---

## [1.0.3] - 2026-02-17

### 🐛 Fixed

**CRITICAL: Actually prevented MCP auto-loading (v1.0.2's approach didn't work)**

v1.0.2's marketplace-level `"mcpServers": []` approach **FAILED** — users still saw "24 MCP servers failed" errors because the `.mcp.json` files in plugin repos were being auto-discovered regardless of marketplace configuration.

**Root cause identified:**
- `.mcp.json` at plugin root is auto-discovered by Claude Code's plugin loader
- Marketplace `"mcpServers": []` only **adds** to what the plugin declares, it **cannot suppress** files already in the repo
- The only way to prevent auto-loading is to **rename the file** so it's not discovered

**Fix implemented:**
- **Renamed `.mcp.json` → `.mcp.json.example`** in both plugin repos (digital-marketing-pro v2.2.1, contentforge v2.0.2)
- Updated plugin READMEs with copy instructions: `cp .mcp.json.example .mcp.json`
- Removed useless `"mcpServers": []` declarations from marketplace.json (they never worked)
- MCP integrations now **truly opt-in** — file must be manually copied and configured

### ✅ Expected Outcome

- ✅ **NO MCP servers auto-load** on plugin installation (file doesn't exist with discoverable name)
- ✅ **NO "X MCP servers failed" errors** on startup
- ✅ Plugins install cleanly without any MCP-related failures
- ✅ "Manage Plugin" shows all 115 skills + 25 agents (digital-marketing-pro) and 3 skills (contentforge)
- ✅ Users who want MCP integrations copy `.mcp.json.example` to `.mcp.json` and configure credentials

### 📝 Technical Notes

The marketplace `"mcpServers"` field is a **component path field** that specifies **additional** MCP configs to load on top of what the plugin repo already declares. An empty array `[]` means "add no additional servers" — it does **NOT** mean "suppress the servers declared by the plugin repo itself."

The only reliable way to prevent `.mcp.json` auto-discovery is to not have the file at that exact location. Renaming it to `.mcp.json.example` prevents auto-discovery.

**Plugin versions updated:**
- digital-marketing-pro: 2.2.0 → 2.2.1 (`.mcp.json` renamed)
- contentforge: 2.0.1 → 2.0.2 (`.mcp.json` renamed)

---

## [1.0.2] - 2026-02-17

### ⚠️ Known Issue

This version's marketplace-level `"mcpServers": []` approach **did not work** — MCP servers were still being auto-loaded from plugin repos. **Upgrade to v1.0.3 immediately.**

### 🐛 Fixed

**CRITICAL: Resolved "Manage Plugin shows nothing" regression from v1.0.1**

v1.0.1 introduced a critical regression where plugins would install without crashing, but "Manage Plugin" would show nothing and redirect back to the platform. The root cause was a misunderstanding of how `"strict": false` works in marketplace.json.

**What `"strict": false` actually does:**
- The marketplace entry becomes the **ENTIRE definition** of the plugin
- The plugin's own `plugin.json` is completely ignored
- Only components explicitly declared in marketplace.json are loaded

By setting `"strict": false` with only `"mcpServers": []` declared, we told Claude Code to install the plugin with **zero components** (no skills, agents, or hooks), which caused the empty plugin management UI.

**Fix implemented:**
- **Removed `"strict": false`** from both plugin entries (digital-marketing-pro and contentforge)
- Kept `"mcpServers": []` to suppress MCP auto-loading
- With default `strict: true`, the plugin's own plugin.json is the authority, and the marketplace entry supplements it
- Skills, agents, and hooks now auto-discover correctly from the plugin repos

### ✅ Expected Outcome

- ✅ Plugins install without Claude Desktop crashing (MCP still suppressed)
- ✅ **"Manage Plugin" now shows all 115 skills + 25 agents** (digital-marketing-pro)
- ✅ **"Manage Plugin" now shows all 3 skills** (contentforge)
- ✅ All plugin functionality works immediately after installation
- ✅ MCP integrations remain opt-in (no auto-loading of unconfigured servers)

### 📝 Technical Notes

The correct marketplace.json configuration uses default `strict: true` (implicit):
```json
{
  "name": "digital-marketing-pro",
  "source": { "source": "github", "repo": "indranilbanerjee/digital-marketing-pro" },
  "mcpServers": [],
  ...
}
```

**No `"strict": false` declaration.** The `mcpServers: []` field in the marketplace entry supplements/overrides the plugin's MCP configuration while allowing skills, agents, and hooks to auto-discover from the plugin repo's default locations.

---

## [1.0.1] - 2026-02-17

### ⚠️ Known Issue

This version introduced a regression where "Manage Plugin" shows nothing after installation. **Upgrade to v1.0.2 immediately.**

### 🐛 Fixed

**CRITICAL: Resolved "Couldn't connect to Claude" error on plugin installation**

The root cause was identified: when users installed plugins from the neels-plugins marketplace, Claude Desktop attempted to start **all 67 MCP servers** (from digital-marketing-pro) or 2 MCP servers (from contentforge) simultaneously on startup. Most MCP servers failed immediately due to missing API keys, environment variables, and credentials, causing a cascade of MCP startup failures that crashed Claude Desktop with "Couldn't connect to Claude" error.

**Fixes implemented:**
- Added `"strict": false` and explicit `"mcpServers": []` to all plugin entries in marketplace.json to suppress MCP auto-loading on installation
- MCP integrations are now opt-in and require manual configuration after plugin installation
- This prevents Claude Desktop from attempting to start unconfigured MCP server processes

### ✨ Changed

- **Added official `$schema` reference** — Marketplace now includes `https://anthropic.com/claude-code/marketplace.schema.json` for proper validation and clearer error messages
- **Aligned structure with official Anthropic format** — Moved `version` and `description` from nested `metadata` object to top level to match the official marketplace.json schema used by Anthropic
- **Improved documentation** — Added MCP setup warnings to both plugin READMEs (digital-marketing-pro and contentforge) to clearly communicate that MCP integrations require manual configuration

### 📝 Technical Notes

**What users will notice:**
- ✅ Plugins install without Claude Desktop crashing
- ✅ "Manage Plugin" button opens the management UI correctly (no more redirects)
- ✅ Plugins don't ask to reinstall after already being installed
- ✅ Claude Desktop starts successfully with plugins installed
- ✅ All skills and agents work immediately

**What changed for MCP integrations:**
- MCP servers are no longer auto-registered during plugin installation
- Users who want MCP integrations (social publishing, CRM sync, ad campaign creation, etc.) must configure them manually following the integration guides
- All plugin functionality works without MCP — MCP is only needed for executing actions on external platforms

**Backward compatibility:**
- Existing users who already have MCP servers configured will continue to work normally
- This change only affects new installations from the marketplace

### 📚 References

- Issue: Claude Desktop "Couldn't connect to Claude" error on plugin installation
- Root cause: MCP server cascade failures during startup
- Solution: Suppress MCP auto-loading via marketplace-level configuration

---

## [1.0.0] - 2026-02-15

### 🎉 Initial Release

**Neel's Plugin Marketplace** — AI-powered plugins for Claude Code and Claude Cowork

**Featured Plugins:**
- **digital-marketing-pro** v2.2.0 — Comprehensive digital marketing execution system with 25 specialist agents, 16 integrated modules, 115 slash commands, 67 MCP integrations, agency operations, multilingual support, and quality assurance layer
- **contentforge** v2.0.0 — Enterprise multi-agent content production with batch processing, content refresh, multilingual support, platform integrations, and analytics

**Marketplace Features:**
- GitHub-based plugin distribution
- Automatic version management
- Plugin metadata and discoverability
- Integration with Claude Code and Cowork

---

[1.8.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.0.4...v1.1.0
[1.0.4]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/indranilbanerjee/neels-plugins/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/indranilbanerjee/neels-plugins/releases/tag/v1.0.0
