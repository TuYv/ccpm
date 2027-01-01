---
name: prosode
description: Train 100% pure-user private channel-specific writing styles - first Standard (9B) style free (+ $3 starter credits), and every $10 paid style automatically trains BOTH Standard (9B, $3/$10 per 1M tokens) and Prosode Pro (35B Thinking, $6/$20 per 1M tokens) under ONE slug with 1 free Gen-2 retrain. Existing accounts can enable Pro on any ready style for free via enable_pro_voice. Supports hosted Streamable HTTP MCP (https://prosode.dev/v1/mcp, OAuth 2.1), OpenAI-compatible HTTP API, and full local GPU / Low-VRAM 8GB self-hosting.
---

# Prosode Agent Skill (`v0.6.0`)

Use this skill whenever the user wants you to draft, translate, or revise human-facing text (emails, Slack replies, PR reviews, X posts, newsletters, technical articles, or essays) in their real writing style instead of generic assistant prose, OR whenever the user wants to train, upgrade, or update a private writing-style LoRA and Cloud Style Playbook.

## Dual-Engine Two-Layer Architecture

Every Prosode writing style pairs two complementary layers under ONE slug:
1. **Pure-User LoRA Prose Renderer (Cadence Layer, zero generic default-tone dilution):**
   - **Standard 9B (`tier='standard'`):** Pure pre-RLHF `Qwen/Qwen3.5-9B-Base` LoRA trained in ~45-60s on GPU (~2 min end-to-end) with 30% shuffled bullet-order synthesis and adaptive step budget. Fast for daily emails, replies, and social posts (`$3.00 / $10.00` per 1M input/output tokens).
   - **Prosode Pro 35B Thinking (`tier='pro'`):** `Qwen/Qwen3.5-35B-A3B` FP8 MoE with native `<think>` planning and anti-slop discipline, ideal for 250-1,000+ word essays, technical articles, and deep rewrites (`$6.00 / $20.00` per 1M tokens; reports `usage.reasoning_tokens` and `usage.prose_tokens`).
   - **Multilingual NLI Guardrail:** `cross-encoder/nli-deberta-v3-small` for English and `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` for French, German, Spanish, Japanese, and multilingual prose.
2. **Cloud Style Playbook (Structure Layer):** Auto-distilled post anatomy, bullet-prep rules, signature moves, taboos, verbatim structural exemplars, and persistent `custom_rules` (`get_voice_playbook`, `update_voice_playbook`, `GET`/`PATCH /v1/voices/:id/playbook`) that survive Generation-2+ retrains across Claude Code, Codex, Cursor, Gemini CLI, and API scripts.

## Step 0: Choose Hosted Cloud vs. Local GPU (Ask Once)

Before provisioning GPUs or installing Python packages, present the two paths clearly:

1. **Hosted Prosode Cloud (`https://prosode.dev`, fastest, zero GPU setup)**
   - First Standard (9B) writing style fine-tune is **free** (+ `$3` free starter drafting credits, no card required, + 1 free Gen-2 polish retrain).
   - Every `$10` paid style automatically trains **BOTH Standard 9B + Prosode Pro 35B Thinking** under ONE slug, with 1 free Gen-2 retrain for both.
   - Existing pre-launch accounts can unlock Prosode Pro 35B on any ready Standard style for **`$0` free** in 1 call via `enable_pro_voice(voice_id='<slug>')` (`$10` flat on post-launch free styles), with zero downtime on Standard 9B while Pro trains (~8-15 min depending on sample count).
   - Connect directly over Streamable HTTP MCP with zero-key Browser OAuth 2.1 + PKCE:
     - Claude Code: `claude mcp add --transport http prosode https://prosode.dev/v1/mcp`
     - Codex CLI: `codex mcp add prosode --url https://prosode.dev/v1/mcp`
     - Gemini CLI: `gemini extensions install https://github.com/jordan-gibbs/prosode`
     - Cursor / MCP JSON: `{"mcpServers":{"prosode":{"type":"http","url":"https://prosode.dev/v1/mcp"}}}`
     - Headless / CI / curl Bearer API keys: create at `https://prosode.dev/app` and pass `Authorization: Bearer <PROSODE_API_KEY>`.
   - Live skill doc: `https://prosode.dev/SKILL.md`

2. **Self-Hosted Open Source (MIT, Local or Cloud CUDA GPU)**
   - **24GB+ CUDA GPU:** Install `engine/requirements.txt` and run `engine/prosode_cli.py` + `mcp/local_mcp_server.py` (vLLM or PEFT + `DeBERTa-v3` / `mDeBERTa` NLI reranker, with distilled Playbook saved in `prosode_meta.json`).
   - **Low-VRAM 8GB+ GPU (experimental):** Use `--low-vram` (4-bit QLoRA via `bitsandbytes`) + `--gguf` export and `--backend llamacpp` with `engine/llamacpp_serve.sh`. See `README.md#low-vram-8gb-gpu`.

If the user has no local CUDA GPU ready, recommend **Hosted Prosode Cloud** first.

---

## Step 1: Onboard & Collect 30-200 Single-Format Samples Automatically

Do not make users manually copy-paste 50 emails or articles. Use your existing browser, CLI, or file tools to collect a clean 30-200 sample corpus (minimum 20 clean samples) from data they already have.

1. Call `get_account_status` and `list_voices` first (read-only) to inspect existing writing styles, compact `playbook_summary`, free style availability, and credit balance.
2. Before calling `train_voice`, ask 2-3 quick onboarding questions (channel/purpose, automated vs. manual workflow, recurring structure & hard taboos) so you can pass `interview_context` and optional `custom_rules`.
3. **Keep formats strictly separate per writing style:** Never mix 20-word X replies with standalone X announcement posts, or 40-word email replies with 1,500-word essays, or Reddit comments with long articles.
4. Collect cleanly from either path:
   - **Path A (User's own writing):** Scan local `.md`/`.mdx`/PR notes, or use an already-authenticated browser session (never bypass logins, 2FA, or CAPTCHAs) to read Sent emails (Gmail/Outlook/Superhuman/Instantly - cleanroom strips quoted tails and mobile signatures), LinkedIn Sent messages vs. public posts, X replies (`with_replies`) vs. standalone posts, or Reddit comments.
   - **Path B (Clone a public editorial style for the user's own business):** Discover 30-150 public articles from an admired engineering blog, newsletter, or changelog via RSS/sitemap, extract only body prose (strip navs, footers, bios, quotes, code-only blocks), and chunk into 120-350 word passages.
5. Run the **Zero-Orphan Cleanroom** ONCE on the full candidate array before training:
   - Hosted MCP: `preview_cleanroom(samples=[...])`
   - Local CLI: `python engine/prosode_cli.py clean samples.jsonl --out clean_samples.jsonl`
   - Target 30-150 surviving clean samples (minimum 20 clean samples enforced by API).

---

## Step 2: Train the Pure-User LoRA + Cloud Style Playbook

### Hosted MCP
1. Call `train_voice(slug="prosode_pm_slack", context_type="general", voice_description="...", interview_context="...", custom_rules=[...], samples=[...])`. If `payment_required: true`, hand the returned `checkout_url` ($10 flat, includes Standard 9B + Pro 35B + 1 free Gen-2 retrain) directly to the user.
2. Poll `get_voice_status(slug="prosode_pm_slack")` every 20-30s until `status === "ready"` (~50s on GPU / ~2 min end-to-end).
   - To add Pro 35B to an existing ready Standard style: call `enable_pro_voice(voice_id="prosode_pm_slack")` and poll `get_voice_status` until `pro_ready === true` (Standard 9B stays live with zero downtime).
   - For zero-downtime Gen-2+ retrains, `voice.status` stays `"ready"` for the live adapter; poll until `voice.generation === target_generation` or `latest_job.status === "ready"`.

### Local GPU
```bash
pip install -r engine/requirements.txt
python engine/prosode_cli.py train \
  --voice pm_slack \
  --samples samples.jsonl \
  --voice-desc "Direct engineer talking to PM on Slack, short paragraphs, zero corporate filler" \
  --interview-context "Internal product updates for engineering PMs. Lead with the blocker or shipping state. No corporate sign-offs." \
  --output ./adapters/pm_slack

# Inspect the auto-distilled V2 Playbook
python engine/prosode_cli.py playbook --adapter ./adapters/pm_slack
```

Rules for base models:
- **ONLY pure pre-RLHF base models** for Standard (`Qwen/Qwen3.5-9B-Base` default, or `google/gemma-4-E4B`), or `Qwen/Qwen3.5-35B-A3B` for Pro 35B.
- **NEVER** pass `-Instruct`, `-Chat`, or `-it` checkpoints to Standard training; `cleanroom.validate_pure_base_model()` rejects them by design.

---

## Step 3: Serve Local Inference (Self-Hosted Only)

```bash
export PROSODE_INTERNAL_SECRET="local-dev-secret"
python engine/prosode_cli.py serve --port 8000
```

Connect the zero-dependency local stdio MCP bridge:
```bash
claude mcp add prosode-local \
  -e PROSODE_LOCAL_URL=http://127.0.0.1:8000 \
  -e PROSODE_INTERNAL_SECRET=local-dev-secret \
  -e PROSODE_ADAPTERS_DIR="$PWD/adapters" \
  -- python "$PWD/mcp/local_mcp_server.py"
```

---

## Step 4: Load Playbook, Lock Framing & Draft (`draft_in_voice`)

You do the thinking; Prosode renders the prose.

1. **Load the Cloud Style Playbook first:** Call `get_voice_playbook(model=<slug>)` (or `GET /v1/voices/:id/playbook`, or `python engine/prosode_cli.py playbook` locally) so your factual `notes` match the author's real post anatomy, bullet-prep rules, custom rules, and `recommended_params` (email-only beats apply only when `format='email'` or `audience='direct'`).
2. **Pass naked choppy 5-12 word telegraphic `notes`:** Keep `target_words` around `1.0x-1.4x` total note words on Standard 9B (and keep notes meaningfully shorter than `target_words` so the LoRA composes fresh cadence rather than gluing verbatim). Include every exact fact, number, dollar figure, date, name, URL, and `@handle`, plus an explicit subject (`I`, `you`, `they`, `@handle`, or exact name) on every bullet. Strip meta-intros/outros (`"Note:"`, `"Here's the thing:"`), empty wrap-ups, unprompted colons/semicolons, and AI contrast templates (`"It's not X, it's Y"`). Pass `source_text` only when translating an existing human draft 1-to-1.
3. **Lock POV, readership, tense, and guardrails via explicit parameters** instead of stuffing instructions into `notes`:
   - `tier`: `'standard'` (fast 9B) or `'pro'` (35B Thinking for long essays / deep rewrites)
   - `person`: `'auto' | 'I' | 'we' | 'none'`
   - `audience`: `'auto' | 'public' | 'direct' | 'team'` or a short readership string (auto-defaults `'public'` on posts/articles so email-trained styles do not leak `'you'/'your'`)
   - `tense`: `'auto' | 'past' | 'present' | 'future'`
   - `goal`: short communicative intent (<=200 chars)
   - `register`: `'auto' | 'casual' | 'plain' | 'technical' | 'formal'`
   - `no_anecdotes`, `strict`, `sentence_audit`, `protected_spans`, `banned_strings`, `avoid`
   - `glossary`: define unfamiliar names/jargon verbatim (whitelisted, never parroted as prose)
   - `context`: optional background context up to 32k tokens
   - `return_candidates`: `1-4` (pass `2-4`, or `4` for non-English, on ONE call at `$0` extra GPU cost instead of firing duplicate parallel retries)
4. **Long-form articles (tables, code, lists, FAQs):** Prosode is a prose renderer. Keep markdown tables, fenced code blocks, and headings verbatim in your orchestrator and route only prose sections to `draft_in_voice`. Use `person='none'`, `no_anecdotes=true`, and `strict=true` for impersonal B2B explainers/FAQs.
5. **Cold-start warming:** If a call returns `warming: true`, poll/retry every **15 seconds** (Standard 9B typically **30-55s** cold, up to **180 seconds** on fallback; warm calls **~2-5s**; Prosode Pro 35B cold boot **~3-5 min**, then **~3-10s** warm).

---

## Step 5: Pre-Delivery Editorial QA & Surgical Patchwise Edits (`revise_in_voice`)

NEVER blindly paste slightly-off output or blindly trust `zero_hallucination: true`. Inspect every sentence against the facts (and check `faithfulness.issues`, `warnings`, `sentence_audit`, and `unsupported_sentences`) BEFORE presenting:

- **`mode: "atomic"` / `delete_sentences` (1-4 word micro-patches + slop/filler pruning, encouraged & safe):**
  - Fix minor POV (`we/our` -> `I/my`), audience (`your <noun>` -> `the/my <noun>`), verb tense (`I've bought` -> `I bought`, `it turns out` -> `it turned out`), exact fact/number/polarity (`"almost ready" -> "ready"`), or punctuation slips via `revise_in_voice(mode="atomic", replacements=[{find, replace}])`.
  - Delete leftover AI slop, hype filler, unprompted email greetings (`"Thanks for the feedback."`), meta-intros/outros, or phrases adding zero factual substance via `delete_sentences` (supports batch `drafts`) or `mode="atomic"` (`replace: ""`) UNLESS `get_voice_playbook` or real samples show it is a direct quirk of the writer's style.
  - Runs in `1ms` at `$0` (0 GPU tokens); deleting junk cannot leak AI cadence.
- **`mode: "reroll_span"` (required for authoring new clauses or sentences):**
  - Bright line: 1-4 word micro-patches + deleting slop/zero-substance filler = YES (`$0` GPU cost); authoring new full clauses or full sentences with the calling LLM = NO (injects synthetic token distributions).
  - Once warm (~2s/call), iterate at sentence/paragraph scale with `target_span` or `paragraph_index` + positive `replacement_facts` (ONLY positive facts; NEVER editing instructions like `"make it shorter"`).
- **`mode: "reroll_full"`:** Use when adding or removing facts across multiple paragraphs, passing updated `source_text` or `replacement_facts`.

---

## Step 6: Cloud Edit Flywheel & Living Playbook (Generation 2+)

After user approval/edits, call `save_voice_edit` with `original_draft` and final `edited_text` (plus optional `edit_note` and `playbook_rule`, or call `update_voice_playbook`). Each writing style includes **1 free Generation-2 polish retrain** (Gen 3+ is `$10` flat) with zero downtime, 2x edit weight, and preserved `custom_rules` and `interview_context`.
