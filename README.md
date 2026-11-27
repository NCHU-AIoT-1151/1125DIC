# LabSteward：實驗室財產管理與採購 AI Agent

> **DIC4**：延續 DIC3 OpenSpec 規格，串接 Overleaf MCP 並撰寫 IEEE Conference LaTeX 論文草稿（含良好排版與故意跑版對照版本）
> 組員：潘兆邠（PAN, ZHAO-BIN）、邱冠霖（CHIU, KUAN-LIN）、林浚偉（LIN, CHUN-WEI）、張皓崴（CHANG, HAO-WEI）、黃翊豪（HUANG, YI-HAO）｜國立中興大學資訊工程學系
> Repository：`https://github.com/NCHU-AIoT-1151/1125DIC`
> Overleaf 專案：`https://www.overleaf.com/project/6b097cb5d54b06ddb43e1fab`
> 狀態：**Proposal stage**。本 Repository 中所有數值目標皆為 Expected Outcomes，尚非實驗結果。

## 核心定位

LabSteward 是一個結合**財產法規知識**與**工具調用**的 Domain AI Agent，涵蓋實驗室財產的「管理」（財產導入、借用登記、殘值預估、財產報廢）與「採購」（確認需求、查詢庫存、上網比價、生成採購清單）兩大流程。

設計原則可濃縮為一句話：

> **LLM 負責理解與協調，確定性工具負責計算，規則引擎負責合規，人負責核准。**

## Four Core Innovations（C1–C4）與可驗證假設

| 編號 | 核心創新 | 研究假設 | 驗證指標 |
|---|---|---|---|
| C1 | LLM 只協調、不判斷（Hybrid LLM + Deterministic Tools） | 金額門檻、年限、折舊交給規則引擎與程式後，法規違規率低於單一 LLM baseline | 法規違規率、任務成功率、pass^4 |
| C2 | 管理與採購打通（Utilize before Acquire） | 採購前強制查庫存，可找出可借用或移撥的閒置設備 | 庫存命中率、避免之重複採購金額 |
| C3 | 雙軌殘值（Book vs. Market Value） | 同時輸出帳面價值與市場估值區間，比單一帳面價值更貼近二手市場行情 | 殘值 MAPE、區間涵蓋率 |
| C4 | 法規可追溯（Traceable Compliance） | 每項建議附法規條文或資料來源並寫入稽核紀錄，可降低文件退件 | 引用正確率、稽核紀錄完整率 |

## DIC4 任務成果總覽（Overleaf MCP + IEEE Conference Paper）

| # | DIC4 任務項目 | 說明 | 對應檔案／證明 |
|---|---|---|---|
| 1 | OpenSpec 完整檔案與嚴格驗證 | 確認 `config.yaml` 與 4 個 change proposals、6 份 capability specs 完整，並通過 `openspec validate --all --strict` | `openspec/`、[`images/OpenSpec工具使用證明.png`](images/OpenSpec工具使用證明.png) |
| 2 | Overleaf MCP 串接 | 以 `@netique/overleaf-mcp`（Socket.IO Web API）串接 Overleaf 專案，支援遠端讀寫、編譯與 log 讀取 | [`images/Overleaf_MCP工具使用證明.png`](images/Overleaf_MCP工具使用證明.png) |
| 3 | IEEE Conference LaTeX（良好排版版） | 基於 `DESIGN.md`、`docs/` 與 `openspec/` 撰寫全英文 `IEEEtran` 雙欄草稿（6 頁、`0 LaTeX errors`、無 Overfull 溢出） | [`paper/main.tex`](paper/main.tex)、[`paper/references.bib`](paper/references.bib)、[`paper/NCHU_AIoT_1125_DIC4(good).pdf`](paper/NCHU_AIoT_1125_DIC4%28good%29.pdf) |
| 4 | IEEE Conference LaTeX（跑版對照版） | 刻意植入單欄超寬表格、超寬 TikZ 圖、長公式與長識別字溢出等 7 項典型跑版問題，供對照檢視 | [`paper/main_broken.tex`](paper/main_broken.tex)、[`paper/NCHU_AIoT_1125_DIC4(broken).pdf`](paper/NCHU_AIoT_1125_DIC4%28broken%29.pdf) |

### 論文排版對照與工具使用證明

#### 良好排版版 vs. 故意跑版版示意圖

| 良好排版版（`paper/main.tex`） | 故意跑版對照版（`paper/main_broken.tex`） |
|---|---|
| ![paper(good)_示意圖](images/paper%28good%29_示意圖.png) | ![paper(bad)_示意圖](images/paper%28bad%29_示意圖.png) |

`main_broken.tex` 刻意植入之 7 項跑版問題（與 `main.tex` 對照）：
1. 作者列使用 `\mbox{...}` 強制單行不換行，超出左右邊界。
2. Table I（9 篇研究總表）降級為單欄 `tabular{llllllll}` 無自動換行，橫向溢出（`Overfull \hbox 555.89pt`）。
3. Table II（能力比較矩陣）改為單欄 `tabular` 並放大欄距，溢出右邊界（`Overfull \hbox 338.93pt`）。
4. Figure 1（TikZ 架構圖）節點寬度設為 `1.45\linewidth` 並加負垂直間距 `\vspace{-0.8cm}`，導致超寬與文字重疊（`Overfull \hbox 113.80pt`）。
5. Section III.A 長串 capability 名稱不允許斷行，衝出欄位間隙（`Overfull \hbox 351.16pt`）。
6. 公式 (2) 為超長單行數學式，向右溢出至鄰欄（`Overfull \hbox 196.79pt`）。
7. Table III（OpenSpec 路線圖）取消 `tabularx` 自動換行，溢出欄寬（`Overfull \hbox 226.42pt`）。

#### 工具使用證明

- **OpenSpec 規格驗證證明**

  ![OpenSpec工具使用證明](images/OpenSpec工具使用證明.png)

- **Overleaf MCP 串接與編譯證明**

  ![Overleaf_MCP工具使用證明](images/Overleaf_MCP工具使用證明.png)

## 前次作業對照（DIC3 Refactor）

| # | 作業要求 | 對應檔案 |
|---|---|---|
| 1 | 安裝 OpenSpec，熟悉 spec-driven development | 下方「OpenSpec 使用方式」、`openspec/` |
| 2 | 整理 A–F 摘要、5 cores、3 trade-offs、10 details | `docs/01-abstract-A2F.md`、`docs/04-deep-research.md` |
| 3 | 將 design.md 轉為 OpenSpec workflow | `DESIGN.md` → `openspec/config.yaml` + `openspec/changes/*` |
| 4 | Introduction refactor | `docs/02-introduction.md` |
| 5 | Related Work refactor | `docs/03-related-work.md` |

## Repository 結構

```text
1125DIC/
├── README.md
├── DESIGN.md                                  # 人讀的系統設計文件（Problem → ... → Limitations）
├── docs/
│   ├── 01-abstract-A2F.md                     # A–F 摘要、300 字中文摘要、IEEE 英文摘要
│   ├── 02-introduction.md                     # 緒論 refactor
│   ├── 03-related-work.md                     # 相關研究 refactor + Article Summary Table
│   └── 04-deep-research.md                    # 5 Mindsets / 3 Controversies / 10 Questions → spec 追溯
├── paper/
│   ├── main.tex                               # IEEE Conference LaTeX 良好排版草稿
│   ├── main_broken.tex                        # IEEE Conference LaTeX 故意跑版對照版本
│   ├── references.bib                         # BibTeX 文獻庫（[1]–[17]）
│   ├── NCHU_AIoT_1125_DIC4(good).pdf          # 良好排版版編譯輸出 PDF
│   └── NCHU_AIoT_1125_DIC4(broken).pdf        # 跑版對照版編譯輸出 PDF
├── images/
│   ├── OpenSpec工具使用證明.png               # OpenSpec CLI 驗證證明截圖
│   ├── Overleaf_MCP工具使用證明.png           # Overleaf MCP 串接與編譯證明截圖
│   ├── paper(good)_示意圖.png                 # 良好排版論文截圖
│   └── paper(bad)_示意圖.png                  # 跑版對照論文截圖
└── openspec/
    ├── config.yaml                            # OpenSpec 2.0 專案脈絡、規格規則與限制
    ├── specs/                                 # 已實作行為的 source of truth（proposal 階段為空）
    └── changes/                               # 依時程拆成四個 change proposal
        ├── add-agent-core/                    # W1–W2：Planner、Guardrail、RBAC、人工核准、稽核
        ├── add-asset-management/              # W3–W6：M1–M4、狀態機、雙軌殘值
        ├── add-procurement/                   # W7–W8：P1–P4、先查庫存、比價、門檻判定
        └── add-evaluation-harness/            # W9–W10：50 題任務、Baseline、指標
```

## OpenSpec 使用方式

```bash
# 1. 安裝（需要 Node.js）
npm install -g @fission-ai/openspec@latest
openspec --version

# 2. 在 repo 根目錄初始化（會依你使用的 AI 工具產生對應設定檔；已存在的 openspec/ 內容會保留）
openspec init

# 3. 檢視與驗證
openspec list                    # 列出進行中的 changes
openspec show add-agent-core     # 檢視單一 change
openspec validate --all --strict # 嚴格驗證全部 changes

# 4. 實作完成後歸檔：把 change 的 spec delta 合併進 openspec/specs/
openspec archive add-agent-core
```

Spec-driven 流程：**Propose（proposal.md + spec deltas）→ Review → Apply（依 tasks.md 實作）→ Archive（合併進 specs/）**。

本專題目前尚未實作，因此所有需求都放在 `openspec/changes/` 中；每完成一個時程階段就 archive 一個 change，`openspec/specs/` 會逐步成為系統行為的正式規格。每個 Requirement 的 Scenario（WHEN / THEN）同時就是 `eval/` 的測試案例來源。

## 快速檢視／複製專案

```bash
git clone https://github.com/NCHU-AIoT-1151/1125DIC.git
cd 1125DIC
openspec validate --all --strict
```
