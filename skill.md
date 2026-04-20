# **🔮 神祕塔羅占卜程式 \- 技術開發規格書 (Skill Specification)**

這份文件定義了「神祕塔羅占卜程式」的核心架構、技術實作細節以及後續擴展藍圖。

## **1\. 專案概述 (Project Overview)**

本專案是一個基於 Web 技術的單機塔羅牌占卜工具，旨在提供使用者具有「儀式感」的線上占卜體驗。

* **核心牌陣**：三牌牌陣（過去、現在、未來）。  
* **互動特色**：洗牌動畫、手動選牌、3D 翻牌效果。  
* **儲存機制**：本機端 LocalStorage 歷史紀錄。

## **2\. 技術棧 (Tech Stack)**

| 項目 | 技術 | 說明 |
| :---- | :---- | :---- |
| **底層** | HTML5 / CSS3 / JavaScript (ES6+) | 確保跨瀏覽器相容性 |
| **樣式** | Tailwind CSS | 快速開發響應式佈局 (RWD) |
| **動畫** | CSS 3D Transforms / Keyframes | 處理翻牌與洗牌視覺效果 |
| **數據** | LocalStorage API | 實現無資料庫的情況下的持久化存儲 |

## **3\. 核心功能規格 (Core Functional Skills)**

### **🎲 牌組邏輯 (Card Logic)**

* **大阿爾克那 (Major Arcana)**：實作 22 張經典牌組。  
* **正逆位系統**：  
  * 抽牌時隨機產生 isUpright 布林值。  
  * CSS 動畫根據正逆位狀態進行 rotateZ(180deg) 處理。  
  * 渲染對應的 upright 或 reversed 文本內容。

### **🎨 互動動畫 (Animation Skills)**

* **洗牌 (Shuffle)**：使用 @keyframes 產生隨機位移與旋轉，模擬牌堆晃動。  
* **翻牌 (Flip)**：利用 backface-visibility: hidden 與 transform: rotateY(180deg) 實作物理性翻轉感。  
* **手動選牌**：管理 22 張牌的點擊狀態，直到計數器達到 3 張後切換至開牌場景。

### **💾 數據持久化 (Data Management)**

* **歷史筆記**：  
  * 存入格式：{ id, date, cards: \[{ name, posLabel, isUpright, text }\] }。  
  * 顯示邏輯：最新紀錄置頂。  
  * 管理功能：實作「刪除單條紀錄」功能。

## **4\. 程式碼結構建議 (Code Structure)**

// \[資料層\] 22張牌的定義  
const tarotData \= \[...\];

// \[狀態層\] 全局變數管理  
let selectedCards \= \[\]; // 儲存當前占卜選取的 3 張牌  
let isShuffling \= false; // 鎖定狀態，避免重複點擊

// \[核心函數\]  
function startShuffle()   // 觸發洗牌動畫與生成蓋牌  
function selectCard()     // 處理使用者選取單張牌的行為  
function revealSpread()   // 執行最終翻牌與解釋文字渲染  
function saveToHistory()  // 將結果封裝並存入 LocalStorage  
function renderHistory()  // 讀取 LocalStorage 並刷新介面

## **5\. 後續開發路線圖 (Roadmap)**

### **第一階段：體驗優化**

* \[ \] 加入環境音樂或洗牌音效。  
* \[ \] 替換純文字，加入 22 張牌的實際圖片。

### **第二階段：邏輯增強**

* \[ \] 增加「每日一抽」功能。  
* \[ \] 支援更多牌陣（如：二選一牌陣、塞爾特十字）。  
* \[ \] 實作完整 78 張牌（加入小阿爾克那）。

### **第三階段：AI 整合**

* \[ \] 串接 Google Gemini API。  
* \[ \] 傳遞選取的牌面資訊給 AI，生成針對性強的個性化占卜建議。

## **6\. 維護說明**

* **清除紀錄**：使用者若清除瀏覽器緩存，LocalStorage 內的紀錄將會消失。  
* **瀏覽器相容性**：需確保支援 CSS 3D Transforms (現代 Chrome, Safari, Edge 皆支援)。

*文件更新日期：2023-10-27*