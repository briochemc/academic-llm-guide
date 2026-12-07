# GenAI tools for coding

::: tip
Most of these tools can read, write, and run code on your machine. Be careful about which directories and credentials they can reach.
:::

::: warning
- Tools and model names change fast. This page was last checked on 8 December 2026.
- <Badge type="warning" text="TBC" /> marks something we could not confirm on an official page.
:::

## There are different ways to use a coding assistant

Every vendor below offers most of these modes:

| Mode | What it is | Good for |
|---|---|---|
| **Chat** | The original ChatGPT interface. Can be on the web, on desktop, or on mobile. | Simple stand-alone questions, explanations, one-off snippets, with little context. |
| **IDE** | An extension for [VS Code](https://code.visualstudio.com/), [JetBrains](https://www.jetbrains.com/), etc., or a dedicated editor like [Zed](https://zed.dev/). Inline completions plus an agent that edits files. | Day-to-day coding in your own environment and seeing diffs in the same window. Works over SSH (e.g., on Gadi). |
| **CLI** | For everything: the agent that has CLI access can read, edit, and run code in the current directory. | Multi-file changes, tests, refactors, etc. Works over SSH (e.g., on Gadi). |
| **Cloud agent** | Runs in the vendor's sandbox on a copy of your repository and returns a pull request. | Delegating a task. Nothing runs on your machine. For developers in charge of large libraries |

There probably are tons of other ways to use these, so feel free to add one if you find it useful.

## Vendors

This is a short list of the most commonly used vendors, not a complete one. Prices are left out because they go stale quickly. The [quality vs cost](#quality-vs-cost) chart below is kept up to date by LiveBench.

### Proprietary

The models run only on the vendor's servers, so your code and prompts are sent to them.

| Vendor | What it offers | Comment |
|---|---|---|
| **OpenAI** (ChatGPT, Codex) | ChatGPT for chat (web, desktop, mobile). Codex is the coding agent: an IDE extension (VS Code, JetBrains, Xcode), a CLI, and a cloud agent. | **UNSW-provided** for staff through ChatGPT Edu. See [GenAI at UNSW](/guidance#chatgpt-edu). Whether UNSW has enabled Codex <Badge type="warning" text="TBC" /> |
| **Anthropic** (Claude) | Claude for chat (web, desktop, mobile). Claude Code is the coding agent: a CLI, extensions for VS Code and JetBrains, and a cloud agent on the web. | Personal account. |
| **Google** (Gemini) | Gemini for chat (web, mobile). Antigravity is the coding agent: a desktop app, a CLI, IDE extensions, and cloud agents. | Personal account. Jules, the earlier cloud agent, closes on 31 December 2026. |
| **GitHub Copilot** | Extensions for VS Code, JetBrains, and other editors, a CLI, and a cloud agent on github.com. | Does not make its own models. You choose between models from OpenAI, Anthropic, Google, and others. Free for verified teachers and students through GitHub Education. |
| **Microsoft Copilot Chat** | Chat only (web, Teams, Edge, mobile). | **UNSW-provided** for all staff and students. Not a coding agent, but fine for questions about code. See [GenAI at UNSW](/guidance#tools-unsw-provides). |

### Open weights

The model weights can be downloaded, so you can run the model on your own hardware and nothing leaves your machine. See [open-weight models on Gadi](/gadi#open-weight-models). The vendors also host these models themselves, and that is as external as any proprietary service. Many other vendors publish open weights (Moonshot's Kimi, Z.AI's GLM, MiniMax, Mistral), but these two are the ones you are most likely to come across:

| Vendor | What it offers | Comment |
|---|---|---|
| **Alibaba** (Qwen) | Qwen Chat on the web. Qwen Code is an open-source CLI agent that also works with models you run locally. | The small Qwen4-35B-A3B (Apache 2.0) fits on a single GPU node. The flagship Qwen4-Max is proprietary. |
| **DeepSeek** | DeepSeek chat on the web. No coding tool of its own. | DeepSeek V4.1 Flash is under the MIT licence, but too large for a workstation. DeepSeek's own service stores data in China. |

Open-weight models are usually driven from a vendor-neutral, open-source agent such as [OpenCode](https://github.com/anomalyco/opencode) or [Cline](https://github.com/cline/cline). To serve a model yourself, use [Ollama](https://github.com/ollama/ollama) or [llama.cpp](https://github.com/ggml-org/llama.cpp) on a workstation, or [vLLM](https://github.com/vllm-project/vllm) on HPC.

## Quality vs cost

[LiveBench](https://livebench.ai/#/insights) scores models on tasks that are refreshed regularly, so the models cannot have seen them in training. It plots each model's score against the cost of a successful task. The chart is live, so it stays current when this page does not:

<iframe src="https://livebench.ai/#/insights" title="LiveBench insights: quality vs cost" loading="lazy" style="width: 100%; height: 720px; border: 1px solid var(--vp-c-divider); border-radius: 8px;"></iframe>

If the chart does not load, open it on [livebench.ai](https://livebench.ai/#/insights).

A few things stood out in the release of 6 November 2026:

- **The top of the table is proprietary.** Gemini 4 Neon, Claude Fable 5.2, and GPT-6.2 Astra lead overall, and the first dozen places all go to Google, Anthropic, and OpenAI.
- **Long tasks separate the models most.** On work that runs for hours, only Claude Fable 5.2 and Gemini 4 Neon score above 80 out of 100. The best open-weight models score about 40.
- **On short bug fixes the gap is small.** DeepSeek V4.1 Flash scores about 80 where the best model, GPT-6.2 Astra, scores 92, at roughly a tenth of the cost per successful task.
- **Models small enough to run locally trail well behind.** Qwen4-35B-A3B scores about 25 on long tasks, so use it for short questions and small edits.

These are general software and office tasks, not research code, so treat the ranking as a rough guide.

::: tip Tip: Context is key!
For any slightly involved task, what you give the agent matters as much as which model you pick:

- **Provide existing data and code.** Point it to the relevant files, a sample of the data, and an example of the output you want.
- **Even better: use it in a dedicated directory** where all the context it needs is there, but be careful it can access it all so don't leave sensitive data in that directory! Also a good idea to use version-control on that directory.
- **Tell the rules to follow.** State the language and packages to use, the conventions of the project, and what it must not touch. Most agents read a standing instructions file in the repository (`AGENTS.md`, or `CLAUDE.md` for Claude Code).
- **Add tests.** Give it a way to check that the code does what it is supposed to do, such as a test suite or a known result to reproduce.
:::

## Sources

- LiveBench: https://livebench.ai/#/insights · https://github.com/LiveBench/LiveBench
- OpenAI: https://learn.chatgpt.com/docs · https://learn.chatgpt.com/docs/codex/ide
- Anthropic: https://code.claude.com/docs/en/overview · https://claude.com/product/overview
- Google: https://antigravity.google/docs/overview/ · https://jules.google/docs/changelog/
- GitHub Copilot: https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot · https://docs.github.com/en/copilot/reference/ai-models/supported-models
- Microsoft: https://learn.microsoft.com/en-us/copilot/overview
- Alibaba: https://github.com/QwenLM/qwen-code · https://huggingface.co/Qwen/Qwen4-35B-A3B
- DeepSeek: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash · https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html

## Examples

Accounts from colleagues of using coding assistants on real research tasks. See [all examples](/examples/), or [contribute your own](/contribute).

<StoryCards category="coding" />
