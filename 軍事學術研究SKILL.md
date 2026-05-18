---
name: military-academic-research
description: >
  系統性軍事學術文獻搜尋與整理技能。適用於國防、認知作戰、資訊戰、
  灰色地帶行動、國家安全等軍事學術研究場景。當使用者提到以下任一情境時
  應主動啟用本技能：撰寫軍事學術論文、需要認知作戰/資訊戰/三戰/全民防衛
  韌性相關文獻清單、準備國防期刊投稿、製作學術研究文獻回顧表格、搜尋
  解放軍論述或NATO智庫報告。輸出格式為結構化表格，含作者/年份/標題/
  來源/核心論點/相關性六欄。Use this skill whenever a user wants to find,
  organize, or review military-academic literature, even if they don't use the
  exact term "systematic review" — phrases like "幫我找文獻", "蒐集資料",
  "整理相關研究" in a defense/security context should all trigger this skill.
---

# 軍事學術研究文獻搜尋技能（Military Academic Research Skill）

## 技能概述

本技能提供完整的軍事學術文獻搜尋流程，涵蓋：
- 研究主題拆解與關鍵詞矩陣建構
- 六類文獻的分層搜尋策略
- 文獻品質評估標準
- 標準化表格輸出格式

適用領域：認知作戰、資訊戰、灰色地帶行動、心理戰、混合戰爭、全民防衛韌性、三戰（心理戰/輿論戰/法律戰）、解放軍戰略、台海安全、AI與認知域作戰

---

## 一、啟動流程：確認研究參數

收到使用者請求後，先確認以下四個參數（若使用者已提供，直接跳至搜尋階段）：

```
1. 研究主題（具體化）
   - 例：「中共對台認知作戰」、「聯合利劍演習信息作戰」、「全民防衛韌性建構」

2. 時間範圍
   - 預設：優先2020年至今；背景理論納入2015年後
   - 若涉及歷史個案：可延伸至2010年後

3. 語言偏好
   - 預設：中文 + 英文雙語
   - 可選：僅中文、僅英文、加入日文

4. 研究用途
   - 碩博士論文 / 期刊投稿 / 研討會報告 / 政策研究報告
   - 決定文獻深度與數量要求
```

---

## 二、關鍵詞矩陣建構

依研究主題建立雙語關鍵詞矩陣，採用「核心詞 × 延伸詞 × 情境詞」三維組合：

### 【認知作戰類主題】關鍵詞矩陣

| 維度 | 中文詞彙 | 英文詞彙 |
|------|---------|---------|
| 核心概念 | 認知作戰、認知域作戰、制腦權 | Cognitive Warfare, Cognitive Domain Operations |
| 戰略框架 | 三戰（心理戰、輿論戰、法律戰）、混合戰爭 | Three Warfares, Hybrid Warfare, Information Operations |
| 技術手段 | 假訊息、深偽技術、資訊操控 | Disinformation, Deepfake, Narrative Warfare |
| 地緣情境 | 台海、聯合利劍、灰色地帶 | Taiwan Strait, Gray Zone, Cross-Strait Relations |
| 防禦反制 | 防衛韌性、全民國防、媒體識讀 | Defense Resilience, Whole-of-Society Defense |

### 搜尋查詢組合範例

```
學術資料庫查詢（AND/OR邏輯）：
- ("認知作戰" OR "認知域作戰") AND "台灣" AND (2020-2025)
- "Cognitive Warfare" AND ("Taiwan" OR "Cross-Strait") AND "PLA"
- "Three Warfares" AND ("information operations" OR "disinformation")
- "制腦權" AND ("解放軍" OR "人工智能")
```

---

## 三、六類文獻搜尋策略

### 類型一：學術期刊論文（最高優先）

**搜尋資料庫：**
- 英文：JSTOR、Google Scholar、Web of Science、Scopus
- 中文：華藝線上圖書館（Airiti）、CNKI（批判性使用）、台灣博碩士論文知識加值系統

**目標期刊（軍事/安全/資訊戰）：**

| 期刊名稱 | 語言 | 定位 |
|---------|------|------|
| Journal of Global Security Studies | 英 | 牛津，高被引 |
| Journal of Information Warfare | 英 | 資訊戰專刊 |
| Journal of Indo-Pacific Affairs | 英 | 美空軍，亞太安全 |
| Security Studies | 英 | 理論與實證並重 |
| 國防雜誌 | 中 | 台灣國防部認可 |
| 問題與研究 | 中 | 政大，兩岸安全 |
| 戰略與評估 | 中 | INDSR出版 |

**篩選標準：**
- 同儕審查（Peer-reviewed）優先
- 引用次數 > 10次（新文獻例外）
- 有明確研究方法章節者優先

---

### 類型二：政府官方文件

**台灣方面：**
- 國防部：國防報告書（每兩年出版）、漢光演習公告
- 國家安全局：年度威脅評估報告
- 行政院資安處：資安威脅年報
- 立法院議事錄：涉及認知作戰質詢記錄

**美國方面：**
- DoD：Annual Report to Congress on PRC Military Developments
- ODNI：Annual Threat Assessment
- State Department：GEC（Global Engagement Center）報告

**取得方式：**
```
台灣國防部官網：https://www.mnd.gov.tw
美國DoD官網：https://www.defense.gov/News/Reports/
ODNI：https://www.odni.gov/index.php/newsroom/reports-publications
```

---

### 類型三：智庫研究報告

**優先搜尋智庫及關鍵詞組合：**

| 智庫 | 網址 | 搜尋重點 |
|------|------|---------|
| CSIS | csis.org | "Taiwan" + "information operations" / "political warfare" |
| RAND | rand.org | "cognitive warfare" / "disinformation" + "China" |
| INDSR（國防安全研究院） | indsr.org.tw | 認知作戰、灰色地帶、防衛韌性 |
| IISS | iiss.org | China military, Asia-Pacific security |
| MERICS | merics.org | China disinformation, Taiwan elections |
| GMF（German Marshall Fund） | gmfus.org | ASD Hamilton 2.0（社群媒體監測） |
| RUSI | rusi.org | Gray zone, Taiwan, hybrid threats |
| Global Taiwan Institute | globaltaiwan.org | Taiwan security, CCP political warfare |

---

### 類型四：國際組織報告

**重點組織與文件類型：**

| 組織 | 文件類型 | 相關性 |
|------|---------|-------|
| NATO Innovation Hub | Cognitive Warfare Exploratory Concept | 理論框架定義 |
| NATO ACT | Warfighting Capstone Concept | 作戰概念演進 |
| Freedom House | Freedom on the Net（年報） | 網路影響作戰量化 |
| Hybrid CoE | Hybrid Threats studies | 混合威脅分類 |
| EU East StratCom | Disinformation Digest | 輿論操控案例 |

---

### 類型五：解放軍官方媒體論述

> ⚠️ **方法論注意：** 解放軍媒體為主要行為者論述（Primary Source），需以批判性視角分析，不可作為事實陳述直接引用，應明確標注「中共官方論述」。

**主要來源：**
- 解放軍報（PLA Daily）：81.cn
- 中國軍網：81.cn
- 環球時報（軍事版）
- 新華社軍事頻道

**搜尋關鍵詞（直接在上述網站搜尋）：**
```
認知域作戰、制腦權、智能化戰爭、輿論戰、心理戰、
信息化條件下局部戰爭、聯合利劍、台海演習
```

**分析框架：** 記錄論述演進時間點、作者職銜、是否出現在軍事教材、是否與演習時間點吻合。

---

### 類型六：主流媒體報導（輔助佐證）

**使用原則：** 僅作為案例事件時間軸佐證，不作為理論來源。

**可信媒體來源：**
- 英文：Reuters、AP、BBC、The Diplomat、Nikkei Asia
- 中文：中央社、聯合報、自由時報（注意立場標注）
- 學術型媒體：War on the Rocks、Lawfare、Foreign Affairs、Foreign Policy

---

## 四、文獻品質評估標準

每筆文獻依以下五項評分（各1分，滿分5分）：

| 評估項目 | 評估標準 |
|---------|---------|
| **可信度（Credibility）** | 是否同儕審查？作者學術背景？機構聲譽？ |
| **時效性（Currency）** | 2020年後優先；理論類可放寬至2015年後 |
| **相關性（Relevance）** | 是否直接處理研究問題？方法論是否可借鑑？ |
| **原創性（Originality）** | 是否有第一手資料、田野調查、或新分析框架？ |
| **可引用性（Citability）** | 是否有DOI/ISSN？是否可在學術論文中引用？ |

**篩選門檻：**
- 核心文獻：4-5分（直接引用）
- 輔助文獻：3分（背景脈絡）
- 排除：2分以下

---

## 五、標準輸出表格格式

### 基本格式（六欄）

```markdown
| 作者 | 年份 | 標題 | 來源/期刊 | 核心論點摘要（50字內）| 與本研究相關性 |
|------|------|------|-----------|---------------------|--------------|
```

### 相關性分級說明

| 等級 | 說明 | 建議用法 |
|------|------|---------|
| **極高** | 直接處理研究核心問題，可作為主要理論框架來源 | 文獻回顧重點引用，方法論借鑑 |
| **高** | 處理相關子議題，提供重要佐證或比較視角 | 文獻回顧引用，論點支撐 |
| **中高** | 提供背景脈絡或周邊議題，間接相關 | 前言或背景鋪陳 |
| **中** | 僅部分相關，需高度選擇性引用 | 腳注補充，不宜大量引用 |

---

## 六、文獻分類架構建議

完成搜尋後，依以下三層架構組織文獻：

```
第一層：國際理論框架（NATO、西方學術界）
   └── 認知作戰定義與理論、混合戰爭框架

第二層：中共戰略論述（解放軍媒體、中國學術）
   └── 制腦權演進、三戰概念、智能化作戰論述

第三層：台灣案例研究（台灣學術、政府報告、智庫）
   └── 對台認知作戰個案、防衛韌性實踐、反制策略
```

此三層架構可直接對應論文文獻回顧章節結構。

---

## 七、執行流程摘要

```
Step 1: 確認研究主題、時間範圍、語言偏好
   ↓
Step 2: 建構雙語關鍵詞矩陣（核心詞 × 延伸詞 × 情境詞）
   ↓
Step 3: 分層搜尋六類文獻（優先序：學術期刊 > 官方文件 > 智庫 > 國際組織 > 解放軍媒體 > 主媒）
   ↓
Step 4: 品質評估（五項評分，門檻 ≥ 3分）
   ↓
Step 5: 填寫標準六欄表格，標注相關性等級
   ↓
Step 6: 依三層架構分類，建議引用策略
   ↓
Step 7: 補充建議搜尋資料庫（告知使用者尚需自行檢索的資源）
```

---

## 八、輸出質量目標

| 用途 | 建議文獻總數 | 學術期刊比例 | 極高/高相關性比例 |
|------|------------|------------|-----------------|
| 碩士論文 | 50-80筆 | ≥ 40% | ≥ 60% |
| 博士論文/期刊論文 | 80-120筆 | ≥ 50% | ≥ 70% |
| 研討會論文 | 20-40筆 | ≥ 30% | ≥ 75% |
| 政策研究報告 | 30-60筆 | ≥ 20% | ≥ 80% |

---

## 附錄：補充資料庫清單

使用者應自行於以下資料庫進行深度搜尋（本技能因網路限制無法完整涵蓋）：

| 資料庫 | 網址 | 特色 |
|-------|------|------|
| Airiti Library（華藝） | airitilibrary.com | 台灣最完整中文學術庫 |
| CNKI 中國期刊全文資料庫 | cnki.net | 大陸論述原典（需批判使用） |
| 台灣博碩士論文加值系統 | ndltd.ncl.edu.tw | 研究生論文 |
| INDSR電子期刊庫 | indsr.org.tw | 國防安全雙週報 |
| ProQuest Dissertations | proquest.com | 英文博士論文 |
| EBSCO Military & Government | ebsco.com | 軍事政府文件資料庫 |
