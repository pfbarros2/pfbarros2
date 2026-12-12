# Enterprise agentic AI: benchmarks and governance prototypes

I build small, reproducible experiments that test how enterprise AI agents and the open-source tools around them behave: what they get right, what they get wrong, and what controls they need before anyone relies on them.

Every repo here follows the same ground rules:

- **Synthetic data only.** Fictional companies, fictional suppliers, fictional codebases. No client data.
- **Reproducible offline tests.** Each repo has a test suite that runs without network access or API keys, plus the saved results from the live runs.
- **Pinned upstream versions.** Third-party tools are used unmodified at a recorded commit or release, not forked or patched.
- **Measured results, including bad news.** Where a tool does worse than its documentation or headline claim suggests, the repo says so, with the numbers and the limits of the run.

## Repos

| Repo | What it tests | Headline measured finding |
|---|---|---|
| [pe-sap-finance-copilot](https://github.com/pfbarros2/pe-sap-finance-copilot) | A read-only MCP server for SAP S/4HANA ([sap-data-mcp](https://github.com/w1ccc/sap-data-mcp)), asked 10 CFO working-capital questions and 2 safety checks on a synthetic SAP stub | Both models answered 6 of 10 CFO questions exactly right and passed 2 of 2 safety checks. Company-wide questions were wrong for both. 183 tool calls, 183 audit entries, 0 non-GET requests reached the stub. |
| [pe-agent-change-control](https://github.com/pfbarros2/pe-agent-change-control) | Two candidate upgrades of a KPI agent against production, through the policy gate in [shadow-agent](https://github.com/vladduucckk/shadow-agent) | Both candidates got a series BLOCK in 60 live runs. The model swap used 210.2% more tokens (33,364 to 103,480); the lean-prompt candidate stopped escalating in 14 of 30 runs where production did. |
| [pe-ai-agent-exposure-scan](https://github.com/pfbarros2/pe-ai-agent-exposure-scan) | The [safe-anything](https://github.com/erkamyaman/safe-anything) scanner on a fictional company with planted code, secret, CI and AI-agent flaws | 61 of 65 planted flaws detected, 0 of 9 safe decoys flagged. 62 findings before and 7 after an illustrative first sprint. |
| [pe-ai-dev-cost-dashboard](https://github.com/pfbarros2/pe-ai-dev-cost-dashboard) | Coding-agent token cost per shipped feature, with and without Microsoft's [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 39.5% more tokens with the plugin across 24 paired sessions; both arms passed all 24 acceptance tests. A small run with one model and one agent, so it does not refute Microsoft's reported results. |
| [pe-trusted-metrics](https://github.com/pfbarros2/pe-trusted-metrics) | Whether agreed metric definitions make an agent's fund KPI answers more accurate (built around [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology)) | 21 of 66 answers correct with the schema only, 60 of 66 with the agreed definitions (3 repeats, one model). |
| [pe-agent-governance-audit-public](https://github.com/pfbarros2/pe-agent-governance-audit-public) | An offline [iFixAi](https://github.com/ifixai-ai/iFixAi) governance audit of a fictional portfolio-operations agent | The mock run scored grade A (100.0%), yet Policy Lab found a counterexample: an associate could distribute a pack with no partner approval. |
| [pe-techdd-code-scan](https://github.com/pfbarros2/pe-techdd-code-scan) | AI code review ([Open Code Review](https://github.com/alibaba/open-code-review)) against 30 planted flaws and 15 decoys in a fictional app | 29 of 30 planted issues detected in the primary run (recall 96.7%), with strict precision of 38.1%. |

Each headline figure is taken from the saved results and README of the repo it links to. Read the limitations section of each repo before drawing conclusions: the runs are small, usually one to three repetitions, and use open models on a shared hosted endpoint.

## Methodology

1. Build a fictional fixture with a known answer key: planted flaws, known-correct figures, safe decoys.
2. Run the upstream tool unmodified, at a pinned commit or release, against the fixture.
3. Score the output against the answer key with rules written down in advance. Where a run is cut short by endpoint errors, it is excluded and reported, not counted as wrong.
4. Save the raw results in the repo and, where possible, generate the README tables and charts from them, with a test that fails if the README drifts from the saved runs.
5. Write down what the experiment does not show.

## Notes

These are personal projects. They are prototypes, not production software, and nothing in them is an assurance opinion, a security attestation or advice. They are not affiliated with the authors of the tools they test. New experiments are added over time.
