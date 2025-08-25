# 🎬 電影訂票系統 (Movie Ticket Booking System)

一個使用 **Java Swing + MySQL** 開發的電影訂票系統，支援會員登入、電影場次選擇、座位挑選、商品加購、訂單管理，並提供後台管理員功能。  

---

## 📌 功能特色
- **會員系統**：註冊 / 登入  
- **電影管理**：上映電影、簡介、預告片連結  
- **場次管理**：日期、時間、影廳、票價  
- **座位選擇**：動態顯示座位狀態 (可選 / 已售)  
- **商品加購**：飲料、爆米花、熱狗、周邊  
- **訂單系統**：訂單確認、付款、找零  
- **報表輸出**：支援 Excel 與 CSV  
- **管理者後台**：會員管理、訂單管理、票房統計、商品統計  

---

## 🖼 前台畫面 (使用者操作流程)

### 1️⃣ 登入畫面
![Login](./images/login.png)

### 2️⃣ 電影資訊
![Movie Info](./images/movie_info.png)

### 3️⃣ 場次選擇
![Showtime](./images/showtime.png)

### 4️⃣ 訂單確認
![Order Confirm](./images/order_confirm.png)

### 5️⃣ 座位選擇
![Seats](./images/seats.png)

### 6️⃣ 商品加購
![Products](./images/products.png)

### 7️⃣ 結帳畫面
![Checkout](./images/checkout.png)

---

## 🖼 後台畫面 (管理員系統)

### 管理者主選單
![Admin](./images/admin.png)

### 會員管理
![Member Manage](./images/member_manage.png)

### 訂單管理
![Order Manage](./images/order_manage.png)

### 電影票房統計
![Movie Chart](./images/movie_chart.png)

### 商品銷售統計
![Product Chart](./images/product_chart.png)

---

## 🏗 系統架構 (MVP)

```
View (Swing UI)  ←→  Presenter (Service)  ←→  Model (DAO/DB)
```

- **View**: JFrame 視窗 (Login, Movies, ShowTimes, Seats, Checkout, AdminFrame, etc.)  
- **Presenter**: Service / ServiceImpl (商業邏輯)  
- **Model**: DAO + MySQL (資料庫 CRUD)  

---

## ⚙️ CRUD 功能表

| 模組   | Create | Read | Update | Delete |
|--------|--------|------|--------|--------|
| 電影   | 新增電影 | 查詢電影 | 修改資訊 | 刪除電影 |
| 場次   | 新增場次 | 查詢場次 | 修改場次 | 刪除場次 |
| 座位   | 建立座位 | 查詢座位 | 更新狀態 | 刪除座位 |
| 訂單   | 建立訂單 | 查詢訂單 | 修改狀態 | 刪除訂單 |
| 商品   | 新增商品 | 查詢商品 | 修改數量 | 刪除商品 |
| 會員   | 新增會員 | 查詢會員 | 修改資料 | 刪除會員 |

---

## 🚀 執行方式
1. Clone 專案
   ```bash
   git clone https://github.com/你的帳號/MovieTicketSystem.git
   ```
2. 匯入 Eclipse (Maven 專案)  
3. 設定 MySQL 資料庫（執行 `db.sql` 建表）  
4. 執行 `Login.java` 進入系統  

---

## 📂 專案結構建議
```
MovieTicketSystem/
│── src/main/java/         # Java 程式碼
│   ├── controller/        # Swing 視窗控制器
│   ├── model/             # 資料模型
│   ├── dao/               # DAO 介面
│   ├── dao/impl/          # DAO 實作
│   ├── service/           # Service 介面
│   ├── service/impl/      # Service 實作
│   └── util/              # 工具類 (DbConnection, BackgroundPanel, Tool...)
│
│── images/                # 截圖 (README 使用)
│   ├── login.png
│   ├── movie_info.png
│   ├── showtime.png
│   ├── order_confirm.png
│   ├── seats.png
│   ├── products.png
│   ├── checkout.png
│   ├── admin.png
│   ├── member_manage.png
│   ├── order_manage.png
│   ├── movie_chart.png
│   └── product_chart.png
│
│── pom.xml                # Maven 設定
│── db.sql                 # 資料庫建表 SQL
│── README.md              # 專案說明
```

---

✍️ 作者：XXX  
📅 日期：2025  
