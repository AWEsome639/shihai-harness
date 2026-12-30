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

## 一次求解怎么走完

1. **读任务**：`task_cards.jsonl` 里挑一条，`data/tasks/` 下取出对应指令。
2. **推契约**：`contract.py` 从指令里读出这次要交什么——交付物、格式、目录形状。
3. **跑求解**：`serve.py` 将 `harness.solve` 挂到 `taskbridge.py` 的 serve 协议上，模型跑完写回交付物。
4. **卡门禁**：`selfcheck.py` 在交之前逐项核——缺文件、格式不对、数值没落地，都在这一步拦住。

前三步出活，第四步决定活能不能交。两个实现（仓库根的 Pi 版、`my-harness/` 的 OpenAI 版）共用第 2、4 步，换的只是中间那一层。

<p align="center">
  <img src="https://aka.doubaocdn.com/s/HprrIWYkii" width="100%" alt="四枚极细电蓝圆环错落悬在暗场，每环右上各带一小段外引弧线，最左一枚内壁透薄荷绿">
</p>

<p align="center">
  <i>四道环，四道门；穿过去的那一枚被点亮。外链为 30 天签票，到期需替换。</i>
</p>

The upstream benchmark itself (dataset, leaderboard, competition kit) is at
<https://ple-bench.com> and <https://github.com/google-research/ple>; the
dev-set data is CC BY 4.0 there. This repository's code is Apache-2.0 —
see [LICENSE](LICENSE).
