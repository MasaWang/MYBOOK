# OMAS — Overall Architecture
# OMAS 總體架構

**Research Result 01｜研究成果 01**  
**Version｜版本：** v0.1 · 2026-12-18  
**Status｜狀態：** Manuscript for review｜正式文稿審閱稿

## English

### 1. Background

Since 2023, we have progressed from using GPT to reasoning models and now to agents capable of planning, calling tools, developing code, and executing tasks autonomously. The manner in which artificial intelligence participates in creative work is undergoing a fundamental change.

OceanAI's next question is: How can agents become an integral part of how OceanAI creates, develops, operates, and manages intelligent spaces?

This involves two concurrent transformations:

- **Agent-Oriented Work Organization:** reorganizing work around agent capabilities, including task assignment, engineering collaboration, knowledge management, and delivery.
- **Agent-Enabled Systems:** enabling agents to enhance products and runtime systems.

People retain direction, major decisions, creative intention, and ultimate responsibility.

**OceanAI 1 — Collective Intelligence System** is the provisional brand name for this system, spoken as OceanAI One. The numeral 1 suggests a visual association with OceanAI's existing diagonal design mark and carries three related meanings:

- I — Intelligence
- 1 — Unity
- One — Act as One

The brand uses 1 as its visual identifier and One to express its philosophy. Multiple agents act together as a whole while retaining their individual roles and responsibilities. OceanAI Multi-Agent System (OMAS) remains the technical architecture name for now.

### 2. The Overall Architecture

The OceanAI Multi-Agent System (OMAS) is a shared multi-agent collaboration system serving knowledge management, engineering development, product creation, and the operation of intelligent spaces.

![OMAS System Overview](https://raw.githubusercontent.com/MasaWang/MYBOOK/db43739e7b249e3cba3ab6f7dbfbadbaabc6a907/11-OceanAI-OMAS/Architecture-Diagrams/OMAS-01-System-Overview.png)

| Agent system | Primary responsibility |
|---|---|
| Knowledge Agent System | Research, documents, repositories, knowledge preservation and continuity. |
| Engineering Agent System | Architecture, software, firmware, hardware, review, testing, and delivery. |
| Operations Agent System | Runtime monitoring, triage, diagnostics, reporting, and recovery recommendations. |
| Spatial Agent System | Understanding spaces, formulating strategies, and authorized execution. |

These systems share knowledge, tools, tasks, and collaboration capabilities. Each may contain several specialized agents.

### 3. Shared Infrastructure and Governance

OMAS provides a common infrastructure: Agent Orchestration; Context & Memory; Tool & Skill Registry; Task & Workflow; Identity & Authorization; Evidence & Evaluation; and Model Gateway.

Identity management, role assignment, and access governance are founded on the confirmed OMAS IAM principles (OMAS-IAM-001 v1.0). The company establishes and owns official repositories, including independent project code repositories. Human contributors use individual accounts; autonomous agents use company-managed service identities with separate, appropriate credentials and permissions.

### 4. Relationship to Runtime and Physical Space

OMAS adds intelligent collaboration capabilities to OceanAI without changing the established ORT, ART, and Artibird architecture.

| System | Responsibility |
|---|---|
| OceanAI | Intelligence Architecture |
| OMAS | Multi-Agent System |
| ORT | Cross-space runtime coordination |
| ART | Local runtime |
| Artibird | Intelligent Device System |

For now, direct agent control over devices remains disabled. Agents may observe, analyze, and recommend. Future authorized strategies may be validated and executed by ORT or ART. An effective strategy deployed locally can continue running independently of the agent, subject to runtime capabilities and applicable safety policies.

The development of OMAS should preserve Continuous Runtime and minimize cloud dependency.

---

## 繁體中文

### 一、背景

從 2023 年開始，我們使用 GPT，到後來的推理模型，再到今天具備規劃、工具調用、程式碼開發和自主任務執行能力的 Agent，人工智能參與創造工作的方式正在發生根本性的變化。

OceanAI 下一階段需要思考的是：如何讓智能體成為 OceanAI 創造、研發、運行及管理智慧空間的有機組成部分？

這涉及兩個同時發生的轉變：

- **Agent-Oriented Work Organization｜面向智能體的工作組織：** OceanAI 可以圍繞 Agent 的工作能力，重新設計任務分配、工程協作、知識管理和成果交付方式。
- **Agent-Enabled Systems｜由智能體增強的產品與運行系統。**

人保留方向選擇、重大決策、創造意志及最終責任。

**OceanAI 1 — Collective Intelligence System｜集體智能系統**，是現階段暫定的品牌名稱，英文口頭稱呼為 OceanAI One。數字 1 與 OceanAI 既有的反斜槓圖形商標形成視覺聯想，並具有三重思想內涵：

- I — Intelligence｜智能
- 1 — Unity｜整體性
- One — Act as One｜協同行動

用 1 建立品牌識別，用 One 表達品牌思想。多個智能體共同形成一個整體，同時保留各自的角色與責任。OceanAI Multi-Agent System（OMAS）現階段仍作為技術架構名稱。

### 二、總體架構

OceanAI Multi-Agent System（OMAS）成為 OceanAI 共用的多智能體協作體系，服務於公司的知識管理、工程研發、產品創造以及智慧空間的實際運行。

![OMAS 總體架構](https://raw.githubusercontent.com/MasaWang/MYBOOK/db43739e7b249e3cba3ab6f7dbfbadbaabc6a907/11-OceanAI-OMAS/Architecture-Diagrams/OMAS-01-System-Overview.png)

| 智能體系統 | 主要職責 |
|---|---|
| Knowledge Agent System｜知識智能體系統 | 研究、文檔、儲存庫、知識保存與繼承。 |
| Engineering Agent System｜工程智能體系統 | 架構、軟體、韌體、硬體、審查、測試及交付。 |
| Operations Agent System｜運維智能體系統 | Runtime 監測、分診、診斷、報告及恢復建議。 |
| Spatial Agent System｜空間智能體系統 | 理解空間、制定策略及授權執行。 |

它們可以各自包含多個專業 Agent，共享知識、工具、任務及協作能力。

### 三、共用基礎設施與治理

OMAS 共用一套技術底座：Agent Orchestration｜智能體協同；Context & Memory｜情境與記憶；Tool & Skill Registry｜工具與技能庫；Task & Workflow｜任務與工作流程；Identity & Authorization｜身分與授權；Evidence & Evaluation｜證據與評估；Model Gateway｜模型閘道。

身分管理、角色分工與權限治理沿用已確認的 OMAS IAM 原則（OMAS-IAM-001 v1.0）。公司建立、持有正式儲存庫，包括各項目獨立程式碼庫。人工工作人員使用各自的帳號，自主智能體則使用公司統一管理的服務身分，配置獨立且適當的憑證和權限。

### 四、與 Runtime 及物理空間的關係

OMAS 的加入，不需要改變我們已經確立的 ORT、ART 和 Artibird 架構。

它將為 OceanAI 的創造活動與運行系統提供一個共用的智能體協作體系。

| 系統 | 主要職責 |
|---|---|
| OceanAI | Intelligence Architecture｜智能架構 |
| OMAS | Multi-Agent System｜多智能體協作系統 |
| ORT | 跨空間運行協同 |
| ART | 本地運行系統 |
| Artibird | Intelligent Device System｜智能設備系統 |

現階段關閉 Agent 的設備直接控制權，未來可以逐步開放。Agent 可以觀察、分析及提出建議。未來經驗證及授權的策略由 ORT 或 ART 執行。在 Runtime 具備相應能力並符合安全策略的條件下，已部署在本地的有效策略可以在 Agent 停止工作時繼續運行。

OMAS 的建設應保留 OceanAI 已經確立的 Continuous Runtime｜持續運行能力，以及最小化雲端依賴的架構原則。

---

## Architecture figures｜相關架構圖

- [01 System Overview｜總體架構](https://github.com/MasaWang/MYBOOK/blob/db43739e7b249e3cba3ab6f7dbfbadbaabc6a907/11-OceanAI-OMAS/Architecture-Diagrams/OMAS-01-System-Overview.png)
- [02 Operations Agent System｜運維智能體系統](https://github.com/MasaWang/MYBOOK/blob/db43739e7b249e3cba3ab6f7dbfbadbaabc6a907/11-OceanAI-OMAS/Architecture-Diagrams/OMAS-02-Operations-Agent-System.png)
- [03 Spatial Agent & Runtime Execution｜空間智能體與 Runtime 執行](https://github.com/MasaWang/MYBOOK/blob/db43739e7b249e3cba3ab6f7dbfbadbaabc6a907/11-OceanAI-OMAS/Architecture-Diagrams/OMAS-03-Spatial-Agent-Runtime-Execution.png)
- [04 Shared Agent Infrastructure｜共用智能體基礎設施](https://github.com/MasaWang/MYBOOK/blob/db43739e7b249e3cba3ab6f7dbfbadbaabc6a907/11-OceanAI-OMAS/Architecture-Diagrams/OMAS-04-Shared-Agent-Infrastructure.png)
