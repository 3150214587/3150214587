<div align="center">

<img src="assets/header-animated.gif" width="100%" alt="MR. K — 琥珀研究所 | Amber Lab">

**車輛工程研究生 · 多領域開源探索者 · 業餘創作者**  
*Vehicle engineering graduate researcher · Open-source explorer · Hobbyist creator*

**以工程方法理解世界，用程式實現好奇心。**  
*Understand the world through engineering. Make curiosity tangible through code.*

<img src="assets/mission-control-animated.gif" width="100%" alt="黑金琥珀研究所任務控制台 | Amber Lab Mission Control: battery science, AI, gaming, culture, fintech, creative tech">

</div>

## ◇ 01｜研究員檔案 · Researcher Profile

我的主線是新能源汽車與動力電池研究，但我的興趣不只在實驗室：我也喜歡 AI、開源軟體、遊戲模組、金融科技、傳統術數與數位創作。  
*My primary focus is electric vehicles and battery research, with interests spanning AI, open-source software, game mods, fintech, traditional divination and digital creativity.*

- 🔋 **科研主線｜Research:** 等效電路模型、電壓恢復、參數辨識與 OCV–SOC。 / Equivalent-circuit models, voltage relaxation, parameter identification and OCV–SOC.
- 🧪 **工程方法｜Engineering:** 可重現的數值流程、資料驗證、測試與科研繪圖。 / Reproducible numerical workflows, data validation, testing and visualization.
- 🌒 **興趣探索｜Exploration:** 用程式把各種好奇心變成自己的小工具。 / Building small tools that turn curiosity into practical experiments.

<!-- recent-progress:start -->
## ◈ 任務紀錄 · Contribution Log

> **2027.01.02｜電池研究 × 開源工程 / Battery Research × Open-source Engineering**
>
> 🏅 已採納 / Adopted　　🔬 同行交流 / Peer discussion　　⚡ 待審 / Awaiting review

| 近期里程碑 / Milestone | 已確認狀態 / Verified status |
| :--- | :--- |
| 🔬 **[PyBaMM #6090](https://github.com/pybamm-team/PyBaMM/issues/6090#issuecomment-8260083154)** | 原議題作者[支持歸一化修正](https://github.com/pybamm-team/PyBaMM/issues/6090#issuecomment-8255177930)，建議保留示例參數並以變更日誌說明已擬合參數的換算；已回覆擬提交容量尺度回歸測試，尚無正式 PR。<br>Issue author supports the normalization correction and migration note; a focused PR with capacity-scaling regression is proposed, not yet submitted. |
| ⚡ **[PyProBE PR #426](https://github.com/ImperialCollegeLondon/PyProBE/pull/426)** | 新增電池循環儀資料轉換的必要欄位驗證，避免缺欄位時寫入無效 Parquet 或覆蓋可用檔案；附兩項合成資料回歸測試，正式 PR 待審。<br>Validate required cycler columns before writing Parquet to prevent invalid cached datasets or overwrite of a valid file; two synthetic regressions submitted for review. |
| 🔬 **[PyProBE #126](https://github.com/ImperialCollegeLondon/PyProBE/issues/126#issuecomment-8258657315)** | 以合成脈衝重現同時間戳取點造成的電阻差異，討論帶載末點與停流階躍定義；待上游回覆。<br>Synthetic pulse reproduction distinguishes end-of-load resistance from interruption resistance; awaiting upstream feedback. |
| ⚡ **[cellpy #168](https://github.com/cellpy/cellpy-core/pull/168)** | 修正放電階段電流衰減方向判定，新增合成資料回歸測試；待審查。<br>Fix discharge-taper classification with synthetic regression tests; awaiting review. |
| ⚡ **[PyBOP #1066](https://github.com/pybop-team/PyBOP/pull/1066)** | 新增單粒子模型（SPM）粒子半徑與擴散係數聯合辨識測試；待審查。<br>Joint particle-radius and diffusivity recovery test for the SPM; awaiting review. |
| 🧪 **[impedance.py #344](https://github.com/ECSHackWeek/impedance.py/pull/344)** | 改善盆地跳躍最佳化中的無效數值試算處理；待上游驗收。<br>Robust handling of invalid numerical trials during basin-hopping; awaiting upstream acceptance. |
| 🏅 **[Kerosene v0.15.6-alpha](https://github.com/ACDevkit/Kerosene/releases/tag/v0.15.6-alpha)** | 跨語系搜尋修正已納入版本，獲[共同作者署名](https://github.com/ACDevkit/Kerosene/commit/71221651296956a5dd7b8a76bd8f037fc5fdd833)。<br>Cross-language search fix released with co-author credit. |
| 🏅 **[Kerosene v0.15.7-alpha](https://github.com/ACDevkit/Kerosene/releases/tag/v0.15.7-alpha)** | 兩項改進正式採納：[輪胎抓地力 #666](https://github.com/ACDevkit/Kerosene/pull/666) 與 [VISE 誤報 #681](https://github.com/ACDevkit/Kerosene/pull/681)，兩次上游提交皆獲共同作者署名；非 PR 直接合併。前者已由維護者實機測試，後者仍待 VISE 實機確認。<br>Two fixes adopted with co-author credit via separate commits rather than direct PR merges; tire-grip fix tested by maintainer, VISE confirmation pending. |
| 📝 **[Kerosene](https://github.com/ACDevkit/Kerosene)** | 1 月 2 日新增三份草稿：[快捷鍵 #693](https://github.com/ACDevkit/Kerosene/pull/693)、[駕駛接管設定 #694](https://github.com/ACDevkit/Kerosene/pull/694)、[跟車間距 #695](https://github.com/ACDevkit/Kerosene/pull/695)。[動物夥伴 #668](https://github.com/ACDevkit/Kerosene/pull/668)、[迷霧畫筆 #683](https://github.com/ACDevkit/Kerosene/pull/683) 已同步新版本；[座標複製 #623](https://github.com/ACDevkit/Kerosene/pull/623) 更新後仍待審查與實機回歸。<br>Three new draft PRs; companion and map brush synced with the release, coordinate-copy update awaiting review and in-game regression. |
| ⚙️ **[Traffic Plow](https://github.com/3150214587/gta6-traffic-plow/releases/tag/v0.6.2-alpha)** | v0.6.2 預覽版已發佈；[v0.6.4-alpha 開發提交](https://github.com/3150214587/gta6-traffic-plow/commit/50ffd79e10c4ae1c3618e6be3ac6f05269fa5fc9) 改善 HUD 繪製與設定選單，尚未核實新版發佈。<br>v0.6.2 preview released; v0.6.4-alpha development commit improves HUD and settings, with no confirmed release yet. |

<!-- recent-progress:end -->

## ◇ 02｜自有專案 · Featured Projects

| 專案 / Project | 領域 / What it does |
| :--- | :--- |
| ⚡ [Battery Figure Toolbox](https://github.com/3150214587/battery-figure-toolbox) | 電池與電化學科研繪圖、可重現匯出。<br>Local-first scientific plotting and reproducible exports. |
| ✦ [清源學術 · Qingyuan Academic Skill](https://github.com/3150214587/qingyuan-academic-skill) | 以證據為本的學術研究與寫作工作流程。<br>Evidence-first academic research and writing workflows. |
| 🖥️ [ChatGPT Virtual Scroll](https://github.com/3150214587/chatgpt-virtual-scrollGPT-) | 長對話虛擬捲動與網頁效能優化。<br>Virtual scrolling for long ChatGPT conversations. |
| 🧰 [Codex Session Toolkit](https://github.com/3150214587/codex-session-toolkit) | Codex 會話歷史檢查、修復及整理的 Python 圖形工具。<br>Python GUI for Codex history inspection and repair. |
| 🎮 [Traffic Plow · 開路先鋒](https://github.com/3150214587/gta6-traffic-plow) | GTA VI 單人遊戲模組與雙語介面實驗。<br>Single-player GTA VI mod and bilingual interface experiment. |

## ◇ 03｜探索地圖 · Exploration Map

這些是正在學習、使用或研究的領域；列出的 Fork 及上游專案並非我的原創作品。  
*These are fields and projects I explore; forks and upstream repositories are not claimed as my own work.*

| 領域 / Field | 探索內容 / Focus |
| :--- | :--- |
| **🔋 電池科研 · Battery Science** | 電化學阻抗、電池資料分析、科學計算。<br>[PyBaMM](https://github.com/pybamm-team/PyBaMM) · [PyBOP](https://github.com/pybop-team/PyBOP) · [PyProBE](https://github.com/ImperialCollegeLondon/PyProBE) · [cellpy](https://github.com/cellpy/cellpy-core) · [impedance.py](https://github.com/ECSHackWeek/impedance.py) · [Research Starter Kit](https://github.com/3150214587/Research-Starter-Kit) (fork). |
| **🤖 AI 與開發工具 · AI & Developer Tools** | Agent、瀏覽器擴充功能、本機模型、研究工作流與自動化。<br>[OpenClaw](https://github.com/openclaw/openclaw) · [Gemini Voyager](https://github.com/3150214587/gemini-voyager) (fork) · [Qwen](https://github.com/QwenLM/Qwen3.8). |
| **🎮 遊戲與硬體 · Gaming & Hardware** | 遊戲模組、本地化、效能探索、PC 硬體與穿戴裝置。<br>[Kerosene](https://github.com/ACDevkit/Kerosene) · [MiBandBLE](https://github.com/3150214587/MiBandBLE) (fork). |
| **☯ 傳統文化與術數 · Traditional Culture & Divination** | 八字、紫微斗數、合婚與歷法排盤的數位化；個人命理平台正在私有開發中。<br>BaZi, Zi Wei Dou Shu, compatibility and calendar algorithms; a private personal platform in development. [ziwei-doushu](https://github.com/3150214587/ziwei-doushu) (fork). 傳統文化探索，並非科學預測。 / Cultural exploration, not scientific prediction. |
| **📊 金融科技 · Fintech** | 量化策略、強化學習、金融資料處理與市場視覺化。<br>Research and educational exploration: [DRL-MultiFactorTrading](https://github.com/3150214587/DRL-MultiFactorTrading) · [stock_datasource](https://github.com/3150214587/stock_datasource) · [OpenStock](https://github.com/3150214587/OpenStock) · [OpenAlice](https://github.com/3150214587/OpenAlice-gupiao) (forks). |
| **🌙 生活與創作 · Life & Creative Tech** | 二次元美學、羽毛球、音樂、影像生成、語音合成與數位創作。<br>Anime aesthetics, badminton, music, image generation, speech synthesis and digital creativity. |

<details>
<summary><b>更多感興趣的開源技術 ｜ More on my technology radar</b></summary>

- **生成式 AI / Generative AI:** [Qwen Image](https://github.com/QwenLM/Qwen-Image-2.1), [MOSS-Image](https://github.com/OpenMOSS/MOSS-Image), [Wan](https://github.com/Wan-Video/Wan2.2), [LTX-2](https://github.com/Lightricks/LTX-2).
- **語音與音樂 / Speech & Music:** [Fish Speech](https://github.com/fishaudio/fish-speech), [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS), [ACE-Step](https://github.com/ACE-Music/ACE-Step-1.5), [CyreneMusic](https://github.com/3150214587/CyreneMusic) (fork).
- **傳統文化資料 / Traditional culture resources:** [niehaixia](https://github.com/3150214587/niehaixia)（公開傳統知識整理庫 / public knowledge-resource repository；僅文化和文獻探索，不作醫療建議 / cultural and textual exploration, not medical advice）。
- **研究與生活工具 / Research & Personal Tools:** [lieflat-charts](https://github.com/3150214587/lieflat-charts) (fork), [Research Starter Kit](https://github.com/3150214587/Research-Starter-Kit) (fork), [MiBandBLE](https://github.com/3150214587/MiBandBLE) (fork).
- **AI 系統與工程 / AI Systems & Engineering:** Agent orchestration, local-first tools, reproducibility, security review, browser tooling.

以上為技術興趣或收藏的上游專案，不代表已完成所有專案的開發或驗證。 / These are interests and upstream projects, not claims of authorship or completed implementations.

</details>

## ◇ 04｜開源任務 · Upstream Contributions

### 🏅 上游版本致謝 / Release credit

[Kerosene v0.15.6-alpha](https://github.com/ACDevkit/Kerosene/releases/tag/v0.15.6-alpha) 已納入我對跨語系搜尋的改進 [#610](https://github.com/ACDevkit/Kerosene/pull/610)，並於[上游提交](https://github.com/ACDevkit/Kerosene/commit/71221651296956a5dd7b8a76bd8f037fc5fdd833) 獲共同作者署名；該 PR 經其他提交納入，並非 GitHub 直接合併。  
*My cross-language search fix (#610) was adopted with co-author credit in an upstream commit; the PR was closed rather than directly merged.*

[Kerosene v0.15.7-alpha](https://github.com/ACDevkit/Kerosene/releases/tag/v0.15.7-alpha) 再納入兩項改進：[輪胎抓地力 #666](https://github.com/ACDevkit/Kerosene/pull/666)（[共同署名提交](https://github.com/ACDevkit/Kerosene/commit/9c461c7dd67b931b3616b53907ffc0d027c92abc)）與 [VISE 介面誤報 #681](https://github.com/ACDevkit/Kerosene/pull/681)（[共同署名提交](https://github.com/ACDevkit/Kerosene/commit/d8e823fdefa6b281af6e56c0c2764d1bb09c781d)）。兩項皆由上游維護者另行提交並正式列入發佈致謝；輪胎修正採用車輛適配的抓地力選擇，VISE 實機確認仍待完成。  
*Two more contributions were adopted in v0.15.7-alpha with separate co-authored commits and release credits; vehicle-compatible tire-grip selection was tested by the maintainer, while VISE in-game confirmation remains pending.*

| 上游專案 / Upstream | 已提交工作 / Submitted work |
| :--- | :--- |
| [PyBaMM](https://github.com/pybamm-team/PyBaMM) | [#6090](https://github.com/pybamm-team/PyBaMM/issues/6090) · 遲滯歸一化的數值實驗與量綱分析；[#5313](https://github.com/pybamm-team/PyBaMM/issues/5313) · 電壓驅動仿真範例。<br>Hysteresis normalization analysis and a voltage-driven simulation example. |
| [cellpy](https://github.com/cellpy/cellpy-core) | [PR #168](https://github.com/cellpy/cellpy-core/pull/168) · 修正放電電流衰減方向判定（開放審查）。<br>Discharge-taper classification fix with regression coverage (open). |
| [PyBOP](https://github.com/pybop-team/PyBOP) | [PR #1066](https://github.com/pybop-team/PyBOP/pull/1066) · 聯合參數辨識測試（開放審查）；[#93](https://github.com/pybop-team/PyBOP/issues/93) · 靈敏度與參數可辨識性分析。<br>Joint parameter-recovery regression test and identifiability analysis (open for review). |
| [PyProBE](https://github.com/ImperialCollegeLondon/PyProBE) | [PR #426](https://github.com/ImperialCollegeLondon/PyProBE/pull/426) · 轉換前驗證必要欄位，防止無效 Parquet 寫入（開放審查）；[#423](https://github.com/ImperialCollegeLondon/PyProBE/issues/423) · 重現恆流工步篩選的取樣頻率敏感性；[#126](https://github.com/ImperialCollegeLondon/PyProBE/issues/126#issuecomment-8258657315) · 重現脈衝末端取點歧義並提出停流電阻取點方法。<br>Required-column validation before Parquet writes (open for review). Reproduced sampling-rate sensitivity and pulse-end sample-selection ambiguity; proposed a current-interruption resistance method. |
| [ECSHackWeek / impedance.py](https://github.com/ECSHackWeek/impedance.py) | [PR #344](https://github.com/ECSHackWeek/impedance.py/pull/344) · 盆地跳躍最佳化的無效數值試算處理；[#336](https://github.com/ECSHackWeek/impedance.py/issues/336) · 合成資料重現與有界最佳化分析。<br>Handling invalid numerical trials during basin-hopping and reproducible optimization analysis; validation ongoing. |
| [ACDevkit / Kerosene](https://github.com/ACDevkit/Kerosene) | [#623](https://github.com/ACDevkit/Kerosene/pull/623) · 座標複製；[#619](https://github.com/ACDevkit/Kerosene/pull/619) · 翻譯回退；[#609](https://github.com/ACDevkit/Kerosene/pull/609) · 雙語模型名稱。<br>Coordinate copy, translation fallback and bilingual localization. 已採納 / Adopted: [#666](https://github.com/ACDevkit/Kerosene/pull/666) 輪胎抓地力 / tire-grip selection；[#681](https://github.com/ACDevkit/Kerosene/pull/681) VISE 誤報 / VISE log warning. <br>草稿 / Draft: [#668](https://github.com/ACDevkit/Kerosene/pull/668) 動物夥伴 / animal companion；[#680](https://github.com/ACDevkit/Kerosene/pull/680) 記憶設定（源於 [#676](https://github.com/ACDevkit/Kerosene/issues/676)） / remembered settings；[#682](https://github.com/ACDevkit/Kerosene/pull/682) 寬體套件 / widebody fitting；[#683](https://github.com/ACDevkit/Kerosene/pull/683) 地圖迷霧畫筆 / map fog brush；[#693](https://github.com/ACDevkit/Kerosene/pull/693) 快捷鍵 / hotkey opt-in；[#694](https://github.com/ACDevkit/Kerosene/pull/694) 駕駛接管 / takeover controls；[#695](https://github.com/ACDevkit/Kerosene/pull/695) 跟車間距 / following-gap rules。另有 [#552](https://github.com/ACDevkit/Kerosene/issues/552) 單機模組功能建議 / offline mod feature request. |
| [aVIary Registry](https://github.com/CrumbleCode/aVIary-registry) | [#396](https://github.com/CrumbleCode/aVIary-registry/issues/396) · Traffic Plow 早期版本已納入目錄；12 月 31 日提交 [v0.6.2-alpha](https://github.com/3150214587/gta6-traffic-plow/releases/tag/v0.6.2-alpha) 預覽版更新資訊，尚未確認目錄更新。<br>Earlier release listed in the registry; v0.6.2-alpha preview details submitted on December 31, registry refresh not confirmed. |
| [Panda-of-Axin / Freepaper](https://github.com/Panda-of-Axin/Freepaper) | [PR #2](https://github.com/Panda-of-Axin/Freepaper/pull/2) · 工作更新序列化與批次重新整理時的介面狀態。<br>Serialize task updates and preserve popup state during batch refreshes. |
| [OpenAI / Codex](https://github.com/openai/codex) | [Issue #55028](https://github.com/openai/codex/issues/55028) · Windows CLI 模型清單與供應商錯誤回報。<br>Windows CLI model-catalog and provider error report. |
| [ClawPanel](https://github.com/qingchencloud/clawpanel) | [Issue #244](https://github.com/qingchencloud/clawpanel/issues/244) · Windows Gateway 重複啟動問題回報。<br>Windows Gateway repeated-start issue report. |

<sub>以上是公開可追溯的提交與問題回報，不宣稱所有 PR 已驗收、合併或發佈。<br>Publicly traceable contributions and reports; no claim that all pull requests have been accepted, merged, or released.</sub>

## ◇ 05｜技能樹 · Skill Tree

- **科研｜Research:** Python · NumPy · SciPy · Pandas · Matplotlib · MATLAB / Simulink（學習中 / learning）
- **開發｜Development:** Git · TypeScript / JavaScript · Luau · 自動化測試 / Automated tests · 靜態網頁 / Static web apps
- **方法｜Method:** 實驗 → 資料 → 建模 → 驗證 → 視覺化 → 文件  
  Experiment → Data → Model → Validate → Visualize → Document

---

<div align="center">

**世界的進步，始於一次認真驗證。**  
*One experiment, one commit, one step forward.*

</div>
