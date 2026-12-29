# shihai-harness

<p align="center">
  <a href="https://awesome639.github.io/repos.html"><img src="https://img.shields.io/badge/Repo%20map-13%20public-3D6BFF?style=flat-square" alt="Repo map"></a>
  <a href="https://awesome639.github.io/"><img src="https://img.shields.io/badge/Site-awesome639.github.io-12D6C4?style=flat-square" alt="Site"></a>
  <a href="https://github.com/AWEsome639"><img src="https://img.shields.io/badge/Profile-AWEsome639-2C5BFF?style=flat-square" alt="Profile"></a>
</p>

<p align="center">
  <img src="https://aka.doubaocdn.com/s/4rO2XyjXKV" width="100%" alt="环形工具带围绕中央的发光核心旋转">
</p>

<p align="center">
  <img src="https://aka.doubaocdn.com/s/v0HWjkDTVc" width="100%" alt="一条长构件穿过校验环，环上刻度被点亮成薄荷绿">
</p>

Autonomous agent harness for Google PLE (Physical-Engineering's Last Exam).

Two harness implementations live here:

- **Repo root** — Pi-based harness: `serve.py` serves `harness.solve` over the
  serve protocol in `taskbridge.py`; `contract.py` derives the deliverable
  contract from a task instruction, `selfcheck.py` gates the deliverables
  before submission. Node dependency is pinned in `package.json`
  (`@earendil-works/pi-coding-agent`); Python dependencies in `requirements.txt`
  (`websockets`, plus `matplotlib` for `make_fig1.py`).
- **`my-harness/`** — OpenAI-API harness with the same contract/selfcheck
  core; see [`my-harness/README.md`](my-harness/README.md). Its
  `requirements.txt` pins `openai` and `websockets`.

`data/tasks/` holds the five dev tasks used locally
(`data-hall-mep-routing`, `fire-test-validation-memo`,
`landscape-sheet-revision`, `roof-deck-design`, `wind-diaphragm-shear`),
and `task_cards.jsonl` the task cards. `submission.yaml` declares the model,
install and serve commands for the evaluation runner.

The upstream benchmark itself (dataset, leaderboard, competition kit) is at
<https://ple-bench.com> and <https://github.com/google-research/ple>; the
dev-set data is CC BY 4.0 there. This repository's code is Apache-2.0 —
see [LICENSE](LICENSE).
