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
| **[TraceTrial-Bench](https://github.com/TraceLite-AI/TraceTrial-Bench)** | [arXiv:2610.32285](https://arxiv.org/abs/2610.32285) · [Report](https://tracelite.ai/trial-by-trace.html) · [Leaderboard](https://tracelite.ai/leaderboard.html) | **95 mechanism-focused tasks** across 7 dimensions (`C`, `E`, `G`, `L`, `O`, `T`, `V`) separating model capability from agent harness reliability |
| **[Judging-by-Evidence](https://github.com/TraceLite-AI/Judging-by-Evidence)** | Research Code | Typed evidence acquisition and verification for Agent-as-a-Judge |
| **[MM-VeriRubric](https://github.com/TraceLite-AI/MM-VeriRubric)** | **EMNLP 2026** | Verifiable evidence-grounded rubrics for multimodal reward models |
| **[DPS](https://github.com/TraceLite-AI/DPS)** | **EMNLP 2026** | Disentangled privileged states for simulator-assisted multi-turn dialogue policy training |
| **[Awesome-Agentic-Environments](https://github.com/TraceLite-AI/Awesome-Agentic-Environments)** | Curated Survey | Papers, benchmarks, and frameworks for building and scaling LLM agent environments |

> **For Foundation-Model & Post-Training Teams**: Looking for contamination-free blind evaluation on our held-out splits or failure-mode diagnostics for RLVR environments? Reach out at [contact@tracelite.ai](mailto:contact@tracelite.ai).

---

## Upstream Ecosystem Contributions

Using **[TraceTrial-Bench](https://github.com/TraceLite-AI/TraceTrial-Bench#ecosystem-impact)** as a diagnostic probe, we actively contribute bug reports, security fixes, and runtime improvements back to 7 major open-source agent ecosystems:

- **[OpenClaw (`openclaw/openclaw`)](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Azsicheng0214)** — P1 security fix **merged** ([#206864](https://github.com/openclaw/openclaw/pull/206864)), plus verified runtime & auth reliability fixes ([#208637](https://github.com/openclaw/openclaw/pull/208637), [#206868](https://github.com/openclaw/openclaw/pull/206868), [#207060](https://github.com/openclaw/openclaw/pull/207060)).
- **[Gemini CLI (`google-gemini/gemini-cli`)](https://github.com/google-gemini/gemini-cli/pull/30521)** — Headless `stream-json` non-zero shell exit fix ([#30521](https://github.com/google-gemini/gemini-cli/pull/30521)) and 8 source-verified bug/feature reports covering shell timeouts, signal exits, backgrounding, and MCP `structuredContent` ([#30542](https://github.com/google-gemini/gemini-cli/issues/30542)–[#30549](https://github.com/google-gemini/gemini-cli/issues/30549)).
- **[Codex CLI (`openai/codex`)](https://github.com/openai/codex/issues?q=is%3Aissue+author%3Azsicheng0214)** — 7 source-verified bug reports on PTY signal propagation, `codex exec --json` streaming completeness, and multi-agent collaboration errors ([#64525](https://github.com/openai/codex/issues/64525), [#64530](https://github.com/openai/codex/issues/64530), [#64531](https://github.com/openai/codex/issues/64531), [#64533](https://github.com/openai/codex/issues/64533), [#64537](https://github.com/openai/codex/issues/64537)–[#64539](https://github.com/openai/codex/issues/64539)).
- **[Hermes Agent (`NousResearch/hermes-agent`)](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+author%3Azsicheng0214)** — 4 runtime/MCP/subagent PRs ([#158167](https://github.com/NousResearch/hermes-agent/pull/158167), [#158214](https://github.com/NousResearch/hermes-agent/pull/158214)–[#158216](https://github.com/NousResearch/hermes-agent/pull/158216)) and official Plugin Catalog listing **merged** (`3f95c1a39e`, [#161482](https://github.com/NousResearch/hermes-agent/pull/161482) → [`plugin-catalog/tracetrial-audit.yaml`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/tracetrial-audit.yaml)) for [`hermes-tracetrial-audit`](https://github.com/TraceLite-AI/hermes-tracetrial-audit).
- **[OpenHands (`software-agent-sdk`)](https://github.com/OpenHands/software-agent-sdk/pulls?q=is%3Apr+author%3Azsicheng0214)** — 10 pull requests addressing fail-closed sub-agent confirmation & security analyzer inheritance ([#7001](https://github.com/OpenHands/software-agent-sdk/pull/7001), `priority:high`), secret rotation masking ([#7003](https://github.com/OpenHands/software-agent-sdk/pull/7003)), cross-restart sub-agent recovery ([#6986](https://github.com/OpenHands/software-agent-sdk/pull/6986)), MCP tool collision isolation & structured payload preservation ([#6988](https://github.com/OpenHands/software-agent-sdk/pull/6988), [#6989](https://github.com/OpenHands/software-agent-sdk/pull/6989)), sub-agent event streaming ([#6997](https://github.com/OpenHands/software-agent-sdk/pull/6997)), entity-preserving condensation ([#6998](https://github.com/OpenHands/software-agent-sdk/pull/6998)), and deterministic terminal timeout/truncation contracts ([#6987](https://github.com/OpenHands/software-agent-sdk/pull/6987), [#7024](https://github.com/OpenHands/software-agent-sdk/pull/7024), [#7025](https://github.com/OpenHands/software-agent-sdk/pull/7025)).
- **[OpenCode (`anomalyco/opencode`)](https://github.com/anomalyco/opencode/pulls?q=is%3Apr+author%3Azsicheng0214)** — Fixes and proposals for direct MCP structured results ([#64838](https://github.com/anomalyco/opencode/pull/64838)), sub-agent session permission inheritance ([#64841](https://github.com/anomalyco/opencode/pull/64841)), non-interactive `--format json` background event streaming ([#64852](https://github.com/anomalyco/opencode/pull/64852)), and native interactive PTY sessions ([#65017](https://github.com/anomalyco/opencode/issues/65017)).
- **[Aider (`Aider-AI/aider`)](https://github.com/Aider-AI/aider/pull/6002)** — Non-interactive `--yes-shell-commands` execution and shell output reflection ([#6002](https://github.com/Aider-AI/aider/pull/6002), [#6003](https://github.com/Aider-AI/aider/issues/6003)).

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
