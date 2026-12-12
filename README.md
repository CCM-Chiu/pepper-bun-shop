# 越來越胡椒餅 訂購與管理系統

完整的前後台網站，包含：

> 📖 後台日常操作請見 [操作說明書.md](操作說明書.md)，前台顧客點餐操作請見 [前台操作說明書.md](前台操作說明書.md)

## 功能
- **前台訂購** (`index.html`)：菜單瀏覽、購物車、會員登入／註冊、下單、訂單通知信
- **後台管理** (`admin.html`)：
  - 販售統計儀表板 + 圖表（Chart.js）
  - 商品管理
  - 訂單管理
  - 會員／管理員帳號管理
  - 備料庫存管理（低庫存警示）、供應商管理
  - 成本營利計算
  - 收款方式管理、站台設定（聯絡信箱等）

## 技術棧
- 前端：純 HTML + Tailwind CSS（CDN 版）
- 資料庫：[Supabase](https://supabase.com/)（PostgreSQL，透過 `@supabase/supabase-js` 存取）
- 密碼雜湊：bcryptjs
- 通知信：EmailJS
- 圖表：Chart.js（僅後台）

## 資料儲存
- **雲端資料庫（Supabase）**：商品 `products`、使用者 `users`、訂單 `orders`、收款方式 `payment_methods`、庫存 `inventory`、供應商 `suppliers`、站台設定 `settings`、後台食材配方 `recipes`，皆存放於 Supabase，多裝置可共用。
- **瀏覽器 localStorage（僅本機）**：購物車內容、登入狀態（`currentUser`）、登入失敗次數節流。

## 使用方式
1. 直接用瀏覽器開啟 `index.html` 開始訂購
2. 點擊「後台管理」或開啟 `admin.html`
3. 後台登入帳密存放於 Supabase 的 `users` 資料表（`role = admin`），密碼以 bcrypt 雜湊比對，無寫死的預設密碼

## 環境設定
網站需要搭配一組已建立好對應資料表（見上方「資料儲存」）的 Supabase 專案，並在 `index.html` / `admin.html` 中設定：
- `SUPABASE_URL`、`SUPABASE_KEY`（Supabase 專案的 URL 與 publishable key）
- EmailJS 的 service ID／template ID（`emailjs.init(...)`、`emailjs.send(...)`）

## 圖片
產品圖片位於 `images/` 資料夾。

---
製作於 2026，可直接部署至任何靜態網站主機（GitHub Pages、Netlify 等）。
