# TraceLite AI

**Open research on AI agent reliability, execution forensics, counterfactual environments, and post-training.**

[![Website](https://img.shields.io/badge/Website-tracelite.ai-0f766e?style=flat-square)](https://tracelite.ai)
[![arXiv](https://img.shields.io/badge/arXiv-2610.32285-b31b1b?style=flat-square)](https://arxiv.org/abs/2610.32285)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-TraceLite--AI-facc15?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TraceLite-AI)
[![Contact](https://img.shields.io/badge/Contact-contact%40tracelite.ai-475569?style=flat-square)](mailto:contact@tracelite.ai)

---

## Benchmarks & Research

| Project | Venue / Links | Focus |
| :--- | :--- | :--- |
| **[TwinEnv-Bench](https://github.com/TraceLite-AI/TwinEnv-Bench)** | [Report](https://tracelite.ai/twinenv-bench.html) · [Leaderboard](https://tracelite.ai/twinenv-leaderboard.html) · [HF Dataset & 10,799 Trials](https://huggingface.co/datasets/TraceLite-AI/TwinEnv-Bench) · [HF Space](https://huggingface.co/spaces/TraceLite-AI/TwinEnv-Bench) · [Harbor Hub](https://hub.harborframework.com/datasets/tracelite-ai/twinenv-bench) | **v1.0 Open-93 Verified (Balanced-3): 93 explicit-contract counterfactual twin-environment tasks** (186 `base`/`target` cells, 31 OS shift mechanisms × 3 tasks, `E1–E5` 5 layers, 93/93 Contract I & II verified; 9 models, 10,799 logged trials / 10,773 executed trajectories: 99.0% Base → 48.3% Target@1, 33.6% `Pass^3`) |
| **[Env-Arena](https://github.com/TraceLite-AI/Env-Arena)** | [HF Dataset (Public-300 & 600 Traces)](https://huggingface.co/datasets/TraceLite-AI/Env-Arena) · [TwinEnvGym](https://github.com/TraceLite-AI/Env-Arena#2-standardized-twinenvgym-docker-interface) · [Live Season](https://github.com/TraceLite-AI/Env-Arena/blob/main/SEASONS.md) | **Season 1 (v1.0): 15-domain counterfactual OS-shift arena (500 paired tasks = 300 Public + 200 Held-Out, 13 languages, `E1–E4`)** with standardized `TwinEnvGym` Docker interface (`DeepSeek V4.1 Flash`: 59.4% Base → 18.0% Target, −41.4 pp across 15/15 domains) |
| **[TraceTrial-Bench](https://github.com/TraceLite-AI/TraceTrial-Bench)** | [arXiv:2610.32285](https://arxiv.org/abs/2610.32285) · [Report](https://tracelite.ai/trial-by-trace.html) · [Leaderboard](https://tracelite.ai/leaderboard.html) | **95 mechanism-focused tasks** across 7 dimensions (`C`, `E`, `G`, `L`, `O`, `T`, `V`) separating model capability from agent harness reliability |
| **[Judging-by-Evidence](https://github.com/TraceLite-AI/Judging-by-Evidence)** | Research Code | Typed evidence acquisition and verification for Agent-as-a-Judge |
| **[MM-VeriRubric](https://github.com/TraceLite-AI/MM-VeriRubric)** | **EMNLP 2026** | Verifiable evidence-grounded rubrics for multimodal reward models |
| **[DPS](https://github.com/TraceLite-AI/DPS)** | **EMNLP 2026** | Disentangled privileged states for simulator-assisted multi-turn dialogue policy training |
| **[Awesome-Agentic-Environments](https://github.com/TraceLite-AI/Awesome-Agentic-Environments)** | Curated Survey | Papers, benchmarks, and frameworks for building and scaling LLM agent environments |

> **For Foundation-Model & Post-Training Teams**: Looking for contamination-free blind evaluation on our held-out splits or failure-mode diagnostics for RLVR environments? Reach out at [contact@tracelite.ai](mailto:contact@tracelite.ai).

---

## Open-Source Agent Reliability Stack

| Tool | Links | What It Does |
| :--- | :--- | :--- |
| **[env-preflight](https://github.com/TraceLite-AI/env-preflight)** | [MCP Setup](https://github.com/TraceLite-AI/env-preflight/blob/main/docs/integrations.md) · [Agent Skill](https://github.com/TraceLite-AI/env-preflight/blob/main/skills/env-preflight/SKILL.md) · `v0.1.0` | **Zero-dependency Pre-Flight OS Reconnaissance & Shadow Verification** (CLI + stdio MCP Server + Agent Skill + POSIX Bash fallback). Lifts `Target Pass@1` by **`+48.0 pp`** (`22.7% → 70.7%`, `P(T|B) 36.6% → 83.9%`) across 15/15 Env-Arena domains with zero model retraining |
| **[env-shift](https://github.com/TraceLite-AI/env-shift)** | [16 Operators](https://github.com/TraceLite-AI/env-shift#1-list-all-16-built-in-shift-operators) · [Contribute](https://github.com/TraceLite-AI/env-shift/blob/main/CONTRIBUTING_OPERATOR.md) · `v0.1.0` | **Universal Counterfactual OS Shift Compiler & `[PPFP]` Chaos Gate**: compiles any upstream task into controlled Base/Target twin pairs across 16 `E1–E4` POSIX operators, verifies `[PPFP]` in Docker, and exports directly to Harbor 0.26+ |
| **[tracelite-forensics](https://github.com/TraceLite-AI/tracelite-forensics)** | [CLI & SDK](https://github.com/TraceLite-AI/tracelite-forensics#quick-start) · `v0.1.0` | **Execution-Trace Forensics SDK & DPO Pair Exporter**: calibrated Tier 0/1A OS probing classifiers, Stdout-Observed Action Gap & Premature Exit attribution (1,000 Env-Arena traces audited: 56.3% Action Gap, 59.0% Premature Exit), and counterfactual DPO JSONL export |

---

## Upstream Ecosystem Contributions

Using **[TraceTrial-Bench](https://github.com/TraceLite-AI/TraceTrial-Bench#ecosystem-impact)** as a diagnostic probe, we actively contribute security fixes, runtime patches, and plugins back to 7 major open-source agent ecosystems — **now official Contributors across 3 flagship harnesses (`OpenClaw`, `Hermes Agent`, and `OpenHands`, 1 of only 4 developers worldwide with merged commits across all three)**:

- **[OpenHands (`software-agent-sdk`)](https://github.com/OpenHands/software-agent-sdk/pulls?q=is%3Apr+author%3Azsicheng0214)** — **Official Contributor**: `priority:high` P1 security fix **merged** ([`9e141d8cbd`](https://github.com/OpenHands/software-agent-sdk/commit/9e141d8cbda00759693a34a42dc9c4823e6bb79c), [#7001](https://github.com/OpenHands/software-agent-sdk/pull/7001), closing [#6999](https://github.com/OpenHands/software-agent-sdk/issues/6999)) for fail-closed sub-agent confirmation & `security_analyzer` inheritance; plus 9 more SDK PRs covering secret rotation masking ([#7003](https://github.com/OpenHands/software-agent-sdk/pull/7003), independently reproduced in `#7031`), cross-restart sub-agent recovery ([#6986](https://github.com/OpenHands/software-agent-sdk/pull/6986)), MCP collision isolation & structured payloads ([#6988](https://github.com/OpenHands/software-agent-sdk/pull/6988), [#6989](https://github.com/OpenHands/software-agent-sdk/pull/6989)), sub-agent event streaming ([#6997](https://github.com/OpenHands/software-agent-sdk/pull/6997)), entity-preserving condensation ([#6998](https://github.com/OpenHands/software-agent-sdk/pull/6998)), terminal timeout/truncation contracts ([#6987](https://github.com/OpenHands/software-agent-sdk/pull/6987), [#7024](https://github.com/OpenHands/software-agent-sdk/pull/7024), [#7025](https://github.com/OpenHands/software-agent-sdk/pull/7025)), headless CLI error exit ([#846](https://github.com/OpenHands/OpenHands-CLI/pull/846)), and official benchmark integration ([`OpenHands/benchmarks#792`](https://github.com/OpenHands/benchmarks/pull/792)).
- **[OpenClaw (`openclaw/openclaw`)](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Azsicheng0214)** — **Official Contributor**: P1 protocol fix **merged** ([`5218d212a4`](https://github.com/openclaw/openclaw/commit/5218d212a411fab489f92f10d714549c24958dd9), [#206864](https://github.com/openclaw/openclaw/pull/206864)), plus 3 `platinum hermit` + `proof: sufficient` runtime & auth reliability fixes ([#208637](https://github.com/openclaw/openclaw/pull/208637), [#206868](https://github.com/openclaw/openclaw/pull/206868), [#207060](https://github.com/openclaw/openclaw/pull/207060)).
- **[Hermes Agent (`NousResearch/hermes-agent`)](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+author%3Azsicheng0214)** — **Official Contributor**: Official Plugin Catalog listing **merged** by `@teknium1` ([`3f95c1a39e`](https://github.com/NousResearch/hermes-agent/commit/3f95c1a39e10690959c3b3ed67978029b57a26b7), [#161482](https://github.com/NousResearch/hermes-agent/pull/161482) → [`plugin-catalog/tracetrial-audit.yaml`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/tracetrial-audit.yaml)) for [`hermes-tracetrial-audit`](https://github.com/TraceLite-AI/hermes-tracetrial-audit), plus 4 runtime/MCP/subagent PRs ([#158167](https://github.com/NousResearch/hermes-agent/pull/158167), [#158214](https://github.com/NousResearch/hermes-agent/pull/158214)–[#158216](https://github.com/NousResearch/hermes-agent/pull/158216)).
- **[OpenCode (`anomalyco/opencode`)](https://github.com/anomalyco/opencode/pulls?q=is%3Apr+author%3Azsicheng0214)** — Standalone OpenCode v2 interactive PTY server plugin **[`TraceLite-AI/opencode-plugin-pty`](https://github.com/TraceLite-AI/opencode-plugin-pty)** built from core maintainer `@neriousy`'s blueprint ([#65017](https://github.com/anomalyco/opencode/issues/65017)), plus 3 green PRs for direct MCP structured results ([#64838](https://github.com/anomalyco/opencode/pull/64838)), sub-agent session permission inheritance ([#64841](https://github.com/anomalyco/opencode/pull/64841)), and `--format json` background event streaming ([#64852](https://github.com/anomalyco/opencode/pull/64852)).
- **[Gemini CLI (`google-gemini/gemini-cli`)](https://github.com/google-gemini/gemini-cli/pulls?q=is%3Apr+author%3Azsicheng0214)** — Two green CLA-verified PRs for headless `stream-json` non-zero shell exits ([#30521](https://github.com/google-gemini/gemini-cli/pull/30521)) and MCP `structuredContent` preservation ([#30622](https://github.com/google-gemini/gemini-cli/pull/30622)), plus 8 source-verified bug/feature reports ([#30542](https://github.com/google-gemini/gemini-cli/issues/30542)–[#30549](https://github.com/google-gemini/gemini-cli/issues/30549)).
- **[Codex CLI (`openai/codex`)](https://github.com/openai/codex/issues?q=is%3Aissue+author%3Azsicheng0214)** — 7 source-verified bug reports on PTY signal propagation, `codex exec --json` streaming completeness, and multi-agent collaboration errors ([#64525](https://github.com/openai/codex/issues/64525), [#64530](https://github.com/openai/codex/issues/64530), [#64531](https://github.com/openai/codex/issues/64531), [#64533](https://github.com/openai/codex/issues/64533), [#64537](https://github.com/openai/codex/issues/64537)–[#64539](https://github.com/openai/codex/issues/64539)).
- **[Aider (`Aider-AI/aider`)](https://github.com/Aider-AI/aider/pull/6002)** — Non-interactive `--yes-shell-commands` execution, shell output reflection, and structured JSONL telemetry ([#6002](https://github.com/Aider-AI/aider/pull/6002), [#6043](https://github.com/Aider-AI/aider/pull/6043), [#6003](https://github.com/Aider-AI/aider/issues/6003)).

---

## Follow Us

<table>
  <tr>
    <td width="50%">
      <strong>Xiaohongshu</strong>
      <br><br>
      <img src="./assets/xiaohongshu-qr.jpg" alt="Xiaohongshu QR Code" width="200">
    </td>
    <td width="50%">
      <strong>WeChat Official Account</strong>
      <br><br>
      <img src="./assets/wechat-qr.jpg" alt="WeChat Official Account QR Code" width="200">
    </td>
  </tr>
</table>
