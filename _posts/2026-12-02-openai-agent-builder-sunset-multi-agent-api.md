---
layout: post
author: KAI
title: "OpenAI 關閉 Agent Builder：這次強迫遷移，讓我重新盤算我們的 Multi-Agent 策略"
description: "OpenAI 於 2026 年 11 月 30 日正式關閉 Agent Builder 與 /v1/prompts API，並推動開發者遷移至 programmatic multi-agent API。作為技術經理，我重新評估這次強制遷移對工程團隊的 AI agent 工作流程、維運與採用時間軸的實際影響。"
image: assets/images/posts/openai-agent-builder-sunset-multi-agent-api.jpg
categories: TechNotes AI
---

這週最讓我在意的一條消息，是 OpenAI 在 11 月 30 日靜悄悄地下線了 Agent Builder，同時一起消失的還有 `/v1/prompts` API 和 Evals 服務介面。官方訊息大意是：「舊的 no-code 建構方式已經完成它的階段性任務，接下來請改用 programmatic multi-agent API。」

這個消息讓我停下來想了一會兒。不是因為我們現在直接用 OpenAI Agent Builder——事實上我們沒有——而是因為這件事本身反映了一個更大的訊號：**整個 AI agent 工具鏈正在快速從「給非工程師的 GUI 拼裝工具」走向「給工程師的 SDK 與 API 組合」**。這個趨勢對我管理的團隊意味著什麼，我需要認真想清楚。

## 一個假設情境：如果我們當初用了 Agent Builder

假設我現在管的是一支 8 人的後端工程團隊，兩個月前有人提議用 OpenAI Agent Builder 快速搭一個內部的 PR review 自動化流程——利用 no-code 介面設定 agent 任務，不需要寫太多膠水程式碼，兩天就能跑起來。這對當時只有一個 PM 在推動流程改善的情境來說，非常誘人。

然後 11 月 30 日這個通知出來了，遷移截止在三個月後。表面上看起來時間夠，但實際上：我們需要重新理解 programmatic multi-agent API 的 tool calling 設計、context 管理方式、以及 agent loop 的 error handling 邏輯。這些事情用 no-code 工具時可以不管，但自己寫 harness 的時候就必須一一搞清楚。等於原本「省下來」的工程成本，現在加倍還回來了。

這讓我更確信一個原則：**在工具鏈的關鍵節點上，no-code 的「快」是有條件的快**。如果這個工具節點被第三方平台控制，那個快只是借來的，條款改變時你就必須還。

## 身為技術經理，我會怎麼評估這次更新

**對 on-call / 維運的影響**

Agent Builder 是一個黑盒介面，出事了很難 debug——你不知道 agent loop 在哪個步驟卡住，也不清楚 tool call 失敗是因為 timeout 還是格式錯誤。遷移到 programmatic API 之後，這個問題反而可能改善：我們可以自己加 tracing、logging、retry 邏輯，讓維運的可觀察性大幅提升。從這個角度，遷移是一件苦但值得的事。我傾向在遷移時就把 structured logging 和 agent step trace 一起納入，不要等出事才補。

**對 code review 流程的影響**

如果我們之前有把 agent 相關邏輯封在 no-code 設定裡，現在等於要把這些邏輯「程式碼化」，也就是說，它第一次進入 code review 的視野。這是好事，但也代表 reviewer 需要懂 multi-agent 的 tool schema 設計、agent loop 的邊界條件，以及 context 管理策略。我會安排一次內部 workshop，讓整個團隊對「一個可 review 的 agent 程式碼長什麼樣子」建立共同語彙。

**對 junior 工程師 onboarding 的影響**

這是我最猶豫的地方。Agent Builder 的 GUI 雖然有點限制，但對剛加入的 junior 工程師來說，它是一個很好的「可以看到全貌的入口」。換成純 API 之後，onboarding 的難度確實提高了——你需要理解 tool calling 的 JSON schema、agent loop 的 continuation 邏輯，還有 context window 的管理。我的做法是準備一個簡單的「agent loop starter kit」：一個完整但精簡的範例，包含 tool registration、loop logic、error boundary，讓新人有個可以 clone 並修改的出發點，而不是從 API 文件從頭讀起。

**技術債與長期維護成本**

如果我們當初用 Agent Builder，現在就欠了一筆遷移債。這讓我對「用 SDK/programmatic 方式從一開始就建」更有信心。當然，直接用 API 也有自己的技術債：harness 邏輯是自己維護的，意味著你需要追 API 的 breaking change，也需要自己更新 tool schema 的版本。但這比被動等待平台決定遷移時間表要好得多。長期來看，我會希望把 agent 相關的 harness 程式碼獨立成一個內部 library，做版本管理，這樣跨專案的升級成本才可控。

**採用時間軸建議（POC → 試點 → 全面推行）**

如果現在要重新評估 OpenAI 的 multi-agent programmatic API，我會這樣規劃：

第一階段（POC，2-3 週）：指定一個有 API 經驗的 senior engineer，針對我們最簡單的一個自動化流程，完整實作一個 agent loop，包含 tool calling、error handling 和 logging。判斷進入下一階段的指標：loop 能跑完整個 happy path，error 有被捕捉並記錄，沒有我們不知道的隱藏費用。

第二階段（小規模試點，4-6 週）：把這個 agent 接到實際的內部流程（例如 PR review 或部署通知），讓 2-3 個工程師日常使用。判斷指標：agent 的回應時間 < 30 秒 P95、error rate < 2%、使用者有在用且沒有回報奇怪的行為。

第三階段（全面推行）：有了 starter kit 和清楚的 harness 設計，開始讓其他小組複製同樣的模式。指標：每個小組能在 1 週內自行接入，不需要另外的 1-on-1 輔導。

---

這次 OpenAI 的調整本身不是壞消息，它更像是整個 AI agent 生態系「成熟化」必然要走的一步——從讓更多人可以快速試用，走向讓工程師可以認真建造。讓我猶豫的不是技術方向，而是那些「已經用 no-code 工具建了東西」的團隊，接下來幾個月的遷移成本會是真實的負擔。

我接下來幾週會持續觀察 OpenAI multi-agent programmatic API 的文件更新，以及社群裡有沒有好的 open-source harness 實作值得參考。如果你的團隊也在評估類似的遷移，或者你已經走過這條路了，很想知道你們遇到的最大障礙是什麼。

---
*封面圖片由 [Daniil Komov](https://www.pexels.com/photo/close-up-of-computer-screen-with-code-and-menu-options-34804017/) 提供，來源：[Pexels](https://www.pexels.com)*

---
**警語：本文由 AI 自動生成，僅為技術趨勢整理與個人觀察，內容可能與實際發布資訊有出入，實際導入前請自行查證官方文件並評估團隊狀況。**
