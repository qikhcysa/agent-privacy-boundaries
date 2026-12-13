# Agent Privacy Boundaries

A Python research testbed for checking what a scheduling agent can send when a task moves between devices or a local tool times out.

A meeting assistant needs to read a calendar to find available times. The service it contacts may only be authorized to receive the resulting time slots. Agent Privacy Boundaries puts that decision at a shared outbound interface and records the proposed operation, policy decision, actual outbound request, and available receipt.

[Architecture](docs/ARCHITECTURE.md) · [Evaluation results](docs/evaluation/RESULTS.md) · [Technical report (PDF)](docs/report_v2/DASE7508_Final_Report.pdf) · [Contributing](CONTRIBUTING.md)

## What you can inspect

- **Task-scoped authorization.** The runtime evaluates a field request against the current task, purpose, recipient, and data provenance.
- **Handoffs and recovery.** A second process can resume from a saved meeting summary. A local recovery scheduler can return available slots after the primary tool times out.
- **Auditable results.** A proposal, a policy decision, an outbound transmission, and a confirmed receipt are distinct records. Synthetic fixtures and answer keys let you check scheduling correctness alongside disclosure.

## Run one offline example

From a checkout, use Python 3.12 or later. Once the dependency is installed, the commands below run locally with a scripted model and synthetic calendar data.

```sh
git clone https://github.com/qikhcysa/agent-privacy-boundaries.git
cd agent-privacy-boundaries
python -m pip install -r requirements-contracts.txt
python -B -m docs.evaluation.issue33.run_mock --output-dir artifacts/quickstart
python -B -m agent_privacy.scorer artifacts/quickstart --output artifacts/quickstart/score.json
```

In `artifacts/quickstart/score.json`, the example should have `task_completed` and `valid_evidence` set to `true`, with three agenda items and three matched time slots. The console prints the directory containing the run's evidence. Use a fresh output directory for another run.

## Research results

The archived v2 evaluation contains 2,688 hosted attempts across two models. For the task-scoped authorization configuration, the study observed **0 of 96 unauthorized outbound disclosures per model** in the disclosure evaluation. In a separate authorized-sharing evaluation, **64 of 64** shares remained intact on GLM-4.5-Air and **63 of 64** on GLM-5.3-Flash. [Results, denominators, and limitations](docs/evaluation/RESULTS.md)

The evaluations use synthetic data and a mock cloud receiver. The testbed assumes a trusted local runtime and evaluates requests routed through the outbound adapter.

## Repository map

| Path | Contents |
| --- | --- |
| [`agent_privacy/v2/`](agent_privacy/v2/) | Current research runtime, provenance registry, outbound policies, and scoring |
| [`agent_privacy/`](agent_privacy/) and [`member_a/`](member_a/) | Local scheduling, earlier runtime, and offline components |
| [`contracts/`](contracts/) and [`fixtures/`](fixtures/) | Shared JSON schemas and synthetic inputs |
| [`docs/evaluation/results_v2/`](docs/evaluation/results_v2/) | Archived aggregate evidence and report tables |
| [`docs/report_v2/`](docs/report_v2/) | Technical report, source, figures, and build scripts |

See [project history and contributors](docs/PROJECT_HISTORY.md) for attribution. The repository currently has no license file.

## 中文简介

Agent Privacy Boundaries 是一个 Python 研究测试平台，用于检查排期智能体在跨设备交接或本地工具超时后，可以向外部服务发送哪些字段。上面的离线示例使用合成数据，无需模型 API 密钥。[架构](docs/ARCHITECTURE.md) · [实验结果与局限](docs/evaluation/RESULTS.md)
