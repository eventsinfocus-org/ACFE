# 新團隊套用指南

## 概述

本指南說明如何為新團隊成員設定 AI 協作環境。

## 前置條件

- GitHub 帳號（加入團隊 Organization）
- Claude 帳號（Pro 或免費皆可）

## 設定步驟

### 1. 加入 GitHub Organization

- 由管理者邀請加入 Organization
- 取得團隊 repo 的 Read 權限

### 2. 建立 Claude Project

- 在 Claude 裡建立專案 Project
- 用途：集中管理專案知識和對話

### 3. 連接知識庫

**方法 A：GitHub Connector（推薦）**
- 在 Claude Project 設定中連接團隊 repo
- 自動同步最新文件

**方法 B：手動上傳**
- 從團隊 repo 下載 `docs/` 資料夾的文件
- 上傳到 Claude Project

### 4. 設定 Custom Instructions

- 從團隊 repo 的 `docs/claude-instructions.md` 複製內容
- 貼到 Claude Project 的 Custom Instructions

### 5. 驗證

- 問 Claude 關於專案的問題，確認能正確回答
- 測試是否能讀取知識庫文件

## 日常使用

- 在 Claude Project 裡進行專案相關對話
- 參考 `docs/` 裡的文件了解系統架構和操作規範
- 有問題在溝通頻道提出

## 注意事項

- 帳密不進 git，由管理者透過安全方式分享
- 遵循團隊的 commit 和回報規範
- 不確定的事先問，不要自己猜
