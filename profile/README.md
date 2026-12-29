<div align="center">
  <h1>IPTO</h1>
  <p><strong>Training data that AI labs can check and people can stand behind.</strong></p>
  <p>We’re building a network where people can share examples of their work on agreed terms, and labs can test whether those examples help models make better decisions.</p>
  <p>
    <a href="https://www.ipto.ai">IPTO</a> ·
    <a href="https://github.com/orgs/ipto-ai/projects/1">Contributor roadmap</a> ·
    <a href="https://docs.ipto.ai">Developer docs</a> ·
    <a href="https://network.ipto.ai">Network</a> ·
    <a href="https://github.com/orgs/ipto-ai/discussions">Discussions</a>
  </p>
</div>

## Introducing IPTO SDK and IPTO Network

Developers can now build supplier integrations for the IPTO data marketplace. Use the [IPTO SDK](https://github.com/ipto-ai/ipto-sdk) for Rust, language bindings and OpenAPI, or install [IPTO Network](https://github.com/ipto-ai/ipto-network) for the CLI, read-only MCP server and three agent skills.

Try a [fictional listing offline](https://github.com/ipto-ai/ipto-network#try-it-offline). Connected requests, supplier responses and hosted MCP are pending the marketplace API rollout.

## Can a lab replay what it received?

**All ten fictional [RL-studio](https://github.com/ipto-ai/RL-studio) traces replayed byte for byte** after packaging with [RLPack](https://github.com/ipto-ai/rlpack). In the finance exercise, 432 decisions went from 97,601 bytes of JSONL to **1,796 bytes** with a signed index and source information. The lab could restore the decisions and reproduce the policy’s score: 9 correct answers on 12 cases held out of training.

| Synthetic delivery | Signed RLPack | Vortex | Lance 2.2 | Parquet Zstd 17 |
|---|---:|---:|---:|---:|
| 1,048,576 decisions | **2.340 MB** | 3.705 MB | 4.110 MB | 2.806 MB |
| 16,384 steps with shared prompts | **2.860 MB** | 6.027 MB | 6.626 MB | 4.137 MB |
| 98,304 steps with many possible actions and frequent rewards | 2.733 MB | **2.688 MB** | 2.869 MB | 3.569 MB |

When several answers share a prompt, RLPack stores the prompt once per group. That saved **52.5% compared with Vortex** in the shared-prompt test. These Windows measurements include the signed delivery record in each RLPack file.

**[Run six examples](https://github.com/ipto-ai/rlpack/tree/main/examples)** · [Compare all six workloads](https://github.com/ipto-ai/rlpack/tree/main/bench) · [Download a signed sample](https://github.com/ipto-ai/rlpack/releases/tag/v0.1.0-alpha.1) · [Explore all 11 projects](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md#one-delivery-across-11-projects) · [Track the work](https://github.com/ipto-ai/.github/issues/10)

## What should a lab get when it buys data?

Suppose an AI assistant pays an invoice twice. A finance specialist can show it two bills that look identical but cover separate deliveries. She can also show it two bills with different reference numbers that cover the same delivery. The difference is in the receiving records.

For a lab, the useful question is whether the assistant learns **when to look for that evidence**. A good delivery makes that question possible to test.

| A lab should be able to ask | What a contributor should be able to show |
|---|---|
| Where did the example come from? | Who prepared and reviewed it, what was reconstructed, and which details were removed. |
| What are we allowed to do with it? | The agreed purpose, permitted uses, compensation, retention and a way to report a problem. |
| What could the agent see at the time? | The information available before the decision, kept separate from the eventual outcome. |
| What counts as a good decision? | A scoring rule, reasonable alternatives and a case where the usual shortcut fails. |
| Did it help? | A comparison on unfamiliar cases, including mistakes the previous model handled correctly. |

We want the person who spots a bad answer to have a way to correct it, get credit for the work and reach the teams using that version.

## Follow one invoice from contributor to lab

[**The Data Merchants**](https://github.com/ipto-ai/the-data-merchants#readme), by [Dipankar Sarkar](https://github.com/dipankar) and IPTO contributors, follows a fictional lab deciding what to buy after a duplicate payment. [Try Chapter 9 with the tools](https://github.com/ipto-ai/the-data-merchants#try-chapter-9-with-the-tools) or [download the second edition (PDF)](https://github.com/ipto-ai/the-data-merchants/releases/download/v2.0.0/the-data-merchants.pdf).

Start with [one fictional invoice decision on your phone](https://github.com/ipto-ai/dmt-mobile#field-exercise-from-the-data-merchants). Then [prepare a desktop offer](https://github.com/ipto-ai/dmt#prepare-the-delivery-from-the-data-merchants), [catch a changed amount](https://github.com/ipto-ai/dmt-cli#check-the-delivery-from-the-data-merchants) and [measure decisions on unfamiliar cases](https://github.com/ipto-ai/RL-studio#reproduce-the-book-experiment). You can also run the finance experiment on its own.

## Turn your organization's policies into practice scenarios

Already using **Claude or ChatGPT** with your organization's approved MCP servers? [Add RL-studio alongside them](https://github.com/ipto-ai/RL-studio/blob/main/docs/scenario-mcp.md). For example, ask your assistant to compare purchasing and receiving rules, then draft two fictional invoices that look alike but require different decisions.

1. **Review the draft.** Ask for policy citations separately. Keep real invoices, names and internal identifiers out of the examples.
2. **Check the cases.** Approve at least two examples per action, then call `scenario_generate`. RL-studio checks for duplicate contexts, missing fields, common identifiers and enough examples to create training and evaluation splits.
3. **Test the decisions.** Have a specialist verify the answers and permissions. [Import the reviewed JSONL](https://github.com/ipto-ai/RL-studio#use-your-own-data) and measure how often the policy gets unfamiliar cases right.

The scenario server is available in [RL-studio's main branch](https://github.com/ipto-ai/RL-studio#generate-scenarios-with-your-organizations-mcp-servers). Claude can run it locally. Supported ChatGPT web workspaces need an approved Secure MCP Tunnel or authenticated HTTPS gateway. Your assistant handles the source connections; RL-studio receives only the cases submitted to its tool.

## Research and tools for AI labs

| If you need to… | Start here |
|---|---|
| Give an agent a realistic place to practice | [Awesome RL Environments](https://github.com/ipto-ai/awesome-rl-environments#readme) — browser, desktop, mobile and robotics tasks |
| Commission examples and understand how reviewers judge them | [Awesome Human Feedback](https://github.com/ipto-ai/awesome-human-feedback#readme) — expert work, preference data, reward models and supplier reports |
| Check whether an agent completed the job | [Awesome Agent Evaluation](https://github.com/ipto-ai/awesome-agent-evaluation#readme) — benchmarks, graders and regression tests |
| Trace a correction to the training runs it affects | [Awesome AI Data Provenance](https://github.com/ipto-ai/awesome-ai-data-provenance#readme) — documentation, lineage, quality and privacy |

[Release directory](https://github.com/ipto-ai/.github/blob/main/RELEASES.md) · [Organization changelog](https://github.com/ipto-ai/.github/blob/main/CHANGELOG.md)

## What you can try today

Our open-source tools cover parts of that process. **The examples are fictional.** Permissions, payment and delivery terms still need to be agreed separately. A file match establishes that the expected file arrived. It cannot establish consent or model quality.

- **[RL-studio](https://github.com/ipto-ai/RL-studio)** — Try 240 practice and evaluation cases in medical administration, finance, creative production, workplace operations and software engineering. Review a decision, run a simple policy and compare its results on cases kept out of training.
- **[DMT desktop](https://github.com/ipto-ai/dmt)** — Collect selected files, inspect missing or duplicate records and prepare an offer.
- **[DMT Mobile](https://ipto-ai.github.io/dmt-mobile/)** — Take notes, inspect files and verify a delivery on your phone, even offline after setup.
- **[DMT CLI](https://github.com/ipto-ai/dmt-cli)** — Ask your assistant to check that a delivery matches the offer before using it.
- **[RLPack](https://github.com/ipto-ai/rlpack)** — Compress RL decisions, sign a delivery and verify it after a direct peer transfer. [Run six examples](https://github.com/ipto-ai/rlpack/tree/main/examples) or [compare sizes and read costs](https://github.com/ipto-ai/rlpack/blob/main/bench/README.md).

![RL-studio practice case showing a software release decision and feedback](https://raw.githubusercontent.com/ipto-ai/RL-studio/main/practice.png)

**A small experiment:** in RL-studio, choose Finance and run 12 epochs. The policy makes 432 decisions on 36 training cases. Check how many of the 12 held-out cases it gets right. Then ask what a thirteenth case would need to test. Repeating a task gives a model more practice; it doesn’t give a lab more independent evidence.

## Read and contribute

Use the [buyer's field sheet](https://github.com/ipto-ai/the-data-merchants/blob/main/chapters/worksheet.tex) to write down what would change your purchasing decision. For the invoice example, would you accept fewer duplicate payments if legitimate suppliers had to wait longer?

If you know a workflow well, [describe a fictional case](https://github.com/orgs/ipto-ai/discussions/3) where two reasonable people might choose differently. Keep real records and personal details private. If you run evaluations, tell us what evidence you would need before accepting a delivery.

[Start with one task](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md) · [Good first issues](https://github.com/search?q=org%3Aipto-ai+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues) · [Integration and outreach plan](https://github.com/ipto-ai/.github/blob/main/outreach/README.md)

The software is MIT licensed. The book is available under CC BY 4.0. Read how we credit [software and data contributors](https://github.com/ipto-ai/RL-studio/blob/main/CREDITS.md) and [book contributors](https://github.com/ipto-ai/the-data-merchants/blob/main/CREDITS.md).
