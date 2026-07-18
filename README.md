<<<<<<< HEAD
# 翠藏－玉石收藏庫存管理系統

手機優先、繁體中文的玉石收藏 PWA 原型。可直接在瀏覽器使用，並加入手機主畫面，像 App 一樣開啟。

## 已完成功能

- 儀表板：庫存、物流、金額、最近新增及待處理事項
- 藏品：四步新增、草稿、編輯、照片、詳情及軟刪除
- 庫存：照片卡片／清單模式、全文搜尋、分類／物流篩選及多種排序
- 賣家：自動彙總購買件數與消費金額
- 統計：類別、物流及收藏成本概覽
- 資料：CSV 匯入／匯出、JSON 完整備份／還原、回收站
- PWA：離線快取、安裝資訊及手機相機上傳
- 內置三件測試藏品

## 使用方法

這是無建置依賴的靜態網站。以任何靜態伺服器開啟：

```bash
python3 -m http.server 4173
```

瀏覽 `http://localhost:4173`。部署到 GitHub Pages、Cloudflare Pages 或 Netlify 亦可。

## 資料及安全說明

目前原型使用瀏覽器 `localStorage`，資料只存在當前瀏覽器。請定期在「設定」下載 JSON 完整備份。登入、跨裝置同步及私有雲端資料庫屬下一階段，建議使用 Supabase Auth、PostgreSQL 與 Storage，並啟用 Row Level Security，確保每位使用者只能讀寫自己的資料。

## 資訊架構

- 首頁：摘要、金額、提醒、最近新增
- 庫存：搜尋、篩選、排序、卡片／清單、藏品詳情
- 新增：基本資料 → 購買資料 → 物流 → 鑑定及收藏
- 賣家：賣家彙總及相關藏品
- 設定：統計、匯入匯出、備份、回收站

## 建議正式版資料表

`users`、`jade_items`、`item_photos`、`sellers`、`orders`、`shipments`、`certificates`、`sales`、`reminders`、`audit_logs`。所有主要表均包含 `user_id`、`created_at`、`updated_at` 及軟刪除欄位；照片存放於私有 Object Storage，資料庫只保存路徑及封面排序。
=======
# jade-inventory
>>>>>>> 2be4c2900dbc1b88dba2cb261a7539e4c3138718
