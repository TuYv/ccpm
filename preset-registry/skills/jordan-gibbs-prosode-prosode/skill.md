---
name: prosode
description: Use when the user asks to write, draft, reply to, or polish human-facing text (emails, Slack replies, PR reviews, X posts, newsletters, technical articles, or essays) in their real writing style, or to train/upgrade a Prosode writing-style LoRA (Standard 9B + Pro 35B Thinking) and Cloud Style Playbook.
---

# Prosode Writing-Style Skill (`v0.6.0`)

Prosode pairs two layers under ONE slug: (1) a **100% pure-user LoRA prose renderer** (**Standard 9B** `Qwen/Qwen3.5-9B-Base`, `$3/$10` per 1M tokens, fast daily emails/posts + **Prosode Pro 35B Thinking** `Qwen/Qwen3.5-35B-A3B` FP8, `$6/$20` per 1M tokens, for 250-1,000+ word essays and deep rewrites; 1st Standard 9B style free + `$3` starter credits; every `$10` extra style trains BOTH Standard + Pro + 1 free Gen-2 retrain; existing pre-launch styles upgrade to Pro free via `enable_pro_voice`), and (2) an auto-distilled **Cloud Style Playbook** (`get_voice_playbook`, `update_voice_playbook`) that survives Gen-2+ retrains, backed by multilingual NLI verification (`cross-encoder/nli-deberta-v3-small` for EN; `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` for FR/DE/ES/JA/multilingual).

## When to call Prosode

Reach for the Prosode MCP tools whenever:
- The user wants an email, Slack reply, customer response, PR comment, social post, technical article, or essay written in their own writing style instead of generic chat-model prose.
- The user wants to train a new single-format writing style, enable Prosode Pro 35B (`enable_pro_voice`), update a Cloud Style Playbook, or retrain from their saved edits.

Prosode only drafts and manages writing styles and playbooks inside the user's workspace. It never sends emails or publishes posts externally.

## Recommended Workflow

1. **Check workspace state first:** Call `get_account_status` and `list_voices` (read-only) to inspect existing ready styles, `playbook_summary`, free-style availability, and credit balance.
2. **Onboard & keep formats strictly separate:** Before calling `train_voice`, ask 2-3 quick setup questions (channel/purpose, automated vs. manual workflow, recurring structure & hard taboos). Never mix 20-word X replies with standalone X posts, or Reddit comments with long essays. Collect 30 to 150 real human-written samples (minimum 20 clean samples) from a single format, run `preview_cleanroom` once, then `train_voice(..., interview_context=..., custom_rules=...)`, and poll `get_voice_status` every 20-30s until `status === "ready"` (~50s on GPU / ~2 min end-to-end). Call `enable_pro_voice(voice_id=<slug>)` on any ready Standard style to add Pro 35B with zero downtime on Standard 9B (poll until `pro_ready === true`).
3. **Load Playbook, lock framing & draft (`draft_in_voice`):**
   - Call `get_voice_playbook(model=<slug>)` before drafting so your factual `notes` follow the author's real post anatomy, custom rules, and `recommended_params`.
   - **Naked choppy 5-12 word telegraphic `notes`:** Keep `target_words` ~1.0x-1.4x total note words on Standard 9B. Strip meta-intros/outros (`"Note:"`, `"Here's the thing:"`), unprompted colons/semicolons, and AI contrast templates (`"It's not X, it's Y"`). Pass `source_text` only for explicit 1-to-1 translation of an existing draft.
   - **Explicit framing locks & guardrails:** Use `tier` (`'standard'|'pro'`), `person` (`'auto'|'I'|'we'|'none'`), `audience` (`'auto'|'public'|'direct'|'team'` or readership string), `tense` (`'auto'|'past'|'present'|'future'`), `goal` (<=200 chars), `register` (`'auto'|'casual'|'plain'|'technical'|'formal'`), `no_anecdotes`, `strict`, `sentence_audit`, `protected_spans`, `banned_strings`, `avoid`, and `glossary` for unfamiliar names/jargon. Include an explicit subject (`I`, `you`, `they`, `@handle`, or exact name) on every bullet.
   - **Long-form markdown:** Keep markdown tables, fenced code blocks, and headings verbatim in your orchestrator; route only prose sections to `draft_in_voice`, passing `return_candidates: 2-4` (4 for non-English) on a single call instead of parallel duplicate retries.
   - **Cold-start warming:** If `warming: true`, retry every 15 seconds (Standard 9B ~30-55s cold, up to 180s on fallback, ~2-5s warm; Pro 35B ~3-5 min cold, ~3-10s warm).
4. **Pre-Delivery Editorial QA (`revise_in_voice`):**
   - Inspect every sentence against the facts plus `faithfulness.issues`, `warnings`, `sentence_audit`, and `unsupported_sentences` (never blindly trust `zero_hallucination: true`).
   - **`mode="atomic"` / `delete_sentences` (`1ms`, `$0`, supports batch `drafts`):** Encouraged for 1-4 word micro-patches (POV `we/our -> I/my`, audience `your -> the/my`, tense, exact facts, punctuation) AND deleting leftover AI slop, meta-intros/outros, or zero-substance filler (`replace: ""` or `delete_sentences`) unless it is a direct quirk of the writer's style.
   - **`mode="reroll_span"` / `"reroll_full"`:** Required whenever authoring new full clauses or full sentences (never write new clauses/sentences with the calling frontier LLM). Pass `target_span` or `paragraph_index` + positive `replacement_facts` only (never chat instructions like `"make it shorter"`).
5. **Save edits & Playbook rules for Gen-2+ retraining:** Call `save_voice_edit(..., playbook_rule=...)` or `update_voice_playbook` (`PATCH /v1/voices/:id/playbook`). Saved edits get 2x weight and custom rules survive zero-downtime `retrain_voice` (1 free Gen-2 retrain per style; poll until `voice.generation === target_generation`).
