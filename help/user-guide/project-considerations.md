---
title: 第2部分：限定範圍專案的考量
description: 瞭解AEM Screens中的內容策略、I/O層、資產型別和對象細分。 閱讀日間元件、業務營運需求及網站整備考量事項。
contentOwner: jsyal
content-type: reference
topic-tags: digital-signage-networks-basics
products: SG_EXPERIENCEMANAGER/6.5/SCREENS
docset: aem65
feature: Overview
role: User, Developer
level: Beginner
exl-id: 7814ee96-9220-45b6-b56e-b48a9da9a319
TQID: 'https://experienceleague.adobe.com/KlRNE9SBHb1VaJJX2noHY-qzGoEOqFLKD22L3vDJ1K8'
product_v2:
  - id: a27b4747-2f72-4fb7-9936-be5d11dd2c4a
    internal-label: Experience Manager Screens
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ae478996-b206-4712-9b0c-dc78a2644453
    internal-label: Integrations
  - id: f18e6c98-d21a-4444-b84b-f327ce464de4
    internal-label: Integrations
  - id: b844878e-e10f-4719-b9dc-dd9b362335de
    internal-label: Configuration and administration
subfeature_v2:
  - id: d60b52d2-425a-4695-8bae-976f27c4fef5
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: fc314d1d-7cb9-4a38-8dbd-8f9b6478f40d
    internal-label: Content strategy
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 6da8abce615318ac06ac4f2cf1c8c4576a3818dc
workflow-type: tm+mt
source-wordcount: '704'
ht-degree: 0%
---
# 第2部分：限定範圍專案的考量 {#part-considerations-as-projects-are-scoped}

>[!IMPORTANT]
>此內容對AEM內部部署/AMS （AEM 6.5LTS和AEM 6.5）有效。 如需AEM as a Cloud Service Screens內容，請參閱[AEM as a Cloud Service指南](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/screens-as-cloud-service/overview/introduction)。

此頁面主要說明第2部分（共5部分），旨在協助團隊成員更瞭解成功部署AEM Screens的售前環節。

## 概觀 {#overview}

下列教學課程涵蓋在專案探索期間必須識別的元素。 其中也包括利害關係人的意見，以評估專案和適當設計的必要準備。

數位招牌計畫的主要元件是成功部署所需的元件：

* 內容策略
* 業務營運需求
* IT與網路環境探索
* 音訊 — 視訊需求
* 裝置規格
* 網站整備

>[!NOTE]
>
>定義內容策略，考量應用程式如何使用軟體、硬體及連線資源，成功實現預期價值。

## 數位招牌中專案考量事項摘要 {#summary-of-project-considerations-in-a-digital-signage}

在開發內容策略時，有幾個考量事項，包括I/O層、資產型別、對象細分和白天時段排程要求。

### I/O層 {#i-o-layers}

I/O會根據感應到的受眾鄰近度來推動有條件的內容播放。 例如，當感應器偵測到鄰近範圍時，內容播放可能會從「吸引」或被動內容變更為「參與」或互動式播放。 在需要根據人口統計提供內容的應用程式中，此功能特別實用。

### 內容資產型別 {#content-asset-types}

為協助您瞭解內容Assets的終端使用者端意圖，請考慮以下幾點：

* 是否從印刷、電視或網路行銷活動中重新利用內容？
* 內容是由靜態影像組成，還是由結合動態饋送元件的範本組成？
* 動畫會以視訊或HTML程式的形式播放嗎？
* 是否有來自內容訂閱服務、社群媒體或RSS彙總服務或API呼叫的第三方整合？
* 影像解析度需求為何？
* 熒幕是標準的16:9外觀比例還是自訂的？ 直向或橫向？
* 是否需要多熒幕視訊壁？ 如果是的話，有哪些設定？
* 內容是否與營運或廣告收入掛鉤，需要容錯移轉策略以防止停機時間？

### 對象細分，時段 {#audience-segmentation-day-parts}

徵集日時段策略可讓終端客戶將其內容分段。 這有助於在適當的時間將訊息目標定位給適當的對象。 此功能對於Advertising或零售網路特別有效，因為許多內容貢獻者佔據了整個播放清單。

### 業務營運需求 {#business-operations-requirements}

在內容策略對話中，業務運作也需定義。 將最終客戶的支援需求正規化，有助於管理部署後的期望，確保支援工作得到適當的衡量。

### 音訊 — 視訊需求 {#a-v-requirements}

掛載情況也需要定義，裝置維修時關於裝置存取的考量也是如此。 這不僅會影響初始安裝人力和裝置建議，也會決定持續的服務與支援需求。

### 網站整備 {#site-readiness}

售前流程的最後一步是決定現場整備。 可透過現場勘測來擷取場地、專案和進度詳細資訊，藉此促進整備程度。 現場整備基本上會在安裝前擷取地點的目前狀態，在技術人員抵達前，呼叫客戶必須準備或計畫處理的任何專案。 通常，這份檢查清單包括電源、資料、傢俱移除和除塵等專案。

## 第2部分：有關限定範圍專案的考量之影片教學課程 {#part-video-tutorial-on-considerations-as-projects-are-scoped}

請依照下列教學課程瞭解內容策略、I/O層、資產型別和對象細分。 閱讀日間部分、業務營運需求及網站整備考量事項。

### 限定範圍專案的考量

>[!VIDEO](https://video.tv.adobe.com/v/3507227?captions=chi_hant)

*瞭解內容策略、I/O層、資產型別和對象細分。 閱讀日間元件、業務營運需求及網站整備考量事項。*

## 下一步 {#the-next-step}

瞭解在專案探索期間識別的元素，以及利害關係人的意見，以評估專案並準備適當的設計。 瞭解整體專案計畫中涉及的關鍵術語。 這些術語包括專案週期、圍繞硬體測試的動作、概念證明、試行方案和轉出。

導覽至&#x200B;**[測試、POC、試行方案和轉出](testing-pocs-pilots-rollouts.md)**&#x200B;以取得詳細資料。

