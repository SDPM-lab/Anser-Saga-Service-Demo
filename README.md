# Anser-Saga-Service-Demo

以 [Anser](https://github.com/SDPM-lab/Anser)（`sdpmlab/anser`）實作 Saga 模式的微服務編排示範。專案是一個 CodeIgniter 4 應用程式，透過 [`sdpmlab/codeigniter4-roadrunner`](https://github.com/SDPM-lab/Codeigniter4-Roadrunner) 在 RoadRunner 上執行，並以 Anser 編排器呼叫產品、訂單、付款、使用者與出貨等 Demo Service 來建立訂單，失敗時執行補償。

> **專案狀態**：`main` 分支最後一次提交為 2023-07-21（`dev` 分支為 2023-07-25），之後沒有再更新，目前不再維護。`composer.json` 要求 `sdpmlab/anser` `^0.1.1`（`composer.lock` 鎖定 v0.1.5），與目前 Anser 的 API 不同。

## 技術組成

| 項目 | 內容 |
| --- | --- |
| 框架 | CodeIgniter 4（`codeigniter4/framework` `^4`），PHP `^7.3 \|\| ^8.0` |
| 伺服器 | RoadRunner（`sdpmlab/codeigniter4-roadrunner`，設定檔 `app/.rr.yaml`，HTTP 監聽 `0.0.0.0:8080`） |
| 編排 | `sdpmlab/anser`（v0.1.5） |
| 容器 | `anser-saga-service`（`webdevops/php:8.1`，主機埠 `8080`）、`anser_DB`（PostgreSQL 11.12，主機埠 `5432`） |

## 指令

### 啟動開發環境

```bash
docker-compose up
```

`anser-saga-service` 容器啟動時會執行 `./rr serve`。`rr` 執行檔與 `psr-worker.php` 不在版本庫中（列於 `.gitignore`），需先安裝依賴並執行 `php spark ciroad:init` 產生。

### 關閉開發環境

```bash
docker-compose down
```

### 初始化安裝依賴（安裝依賴後須重啟容器）

```bash
docker-compose exec anser-saga-service composer install
docker-compose exec anser-saga-service php spark ciroad:init
docker-compose restart
```

## 服務設定

`app/app/Anser/ServiceConfig.php`（由 `app/app/Config/Events.php` 載入）以 `ServiceList::addLocalService()` 註冊下列服務，位址與埠號讀取自 CodeIgniter 的 `.env`：

| 服務名稱 | 環境變數 |
| --- | --- |
| `order_service` | `ORDER_SERVICE_IP`、`ORDER_SERVICE_PORT` |
| `product_service` | `PRODUCT_SERVICE_IP`、`PRODUCT_SERVICE_PORT` |
| `payment_service` | `PAYMENT_SERVICE_IP`、`PAYMENT_SERVICE_PORT` |
| `user_service` | `USER_SERVICE_IP`、`USER_SERVICE_PORT` |
| `shipping_service` | `SHIPPING_SERVICE_IP`、`SHIPPING_SERVICE_PORT` |

`app/env` 範本只列出了 product、order、payment 三組設定，使用者與出貨服務的變數需要自行補上。

## 可用路由

路由定義於 `app/app/Config/Routes.php`（已關閉自動路由）：

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| GET | `/createOrder` | 執行 `CreateOrder` 編排器：取得商品 → 建立訂單 → 扣庫存 → 建立付款，失敗時依 `CreateOrderSaga` 補償 |
| GET | `/complexCreateOrder` | 執行 `ComplexCreateOrder` 編排器：在上述流程外再加上使用者驗證、建立出貨與錢包扣款 |
| GET | `/restartCreateOrderOrchestratorByServerName` | 以伺服器名稱重啟快取中的 `CreateOrder` 編排器 |
| GET | `/restartCreateOrderOrchestratorByClassName` | 以類別名稱重啟快取中的 `CreateOrder` 編排器 |
| GET | `/restartCreateOrderOrchestratorByServerNameAndNeedRestart` | 同上（依伺服器名稱），補償後重新執行 |
| GET | `/restartCreateOrderOrchestratorByClassNameAndNeedRestart` | 同上（依類別名稱），補償後重新執行 |

`createOrder` 與 `complexCreateOrder` 會讀取請求的 JSON 內容中的 `memberKey` 與 `products`。重啟相關路由使用 Redis 快取（連線位址寫在 `app/app/Controllers/OrderRestarter.php`），而兩個編排器中啟用快取的程式碼目前是註解狀態。

## 專案結構

```
app/                          # CodeIgniter 4 專案根目錄（掛載到容器的 /app）
└── app/
    ├── Anser/
    │   ├── ServiceConfig.php # 服務清單
    │   ├── Orchestrators/    # CreateOrder、ComplexCreateOrder
    │   ├── Sagas/            # CreateOrderSaga（補償邏輯）
    │   ├── Services/         # Order、Product、Payment、User、Shipping 服務的 Action
    │   └── Filters/
    └── Controllers/          # Order、OrderRestarter
nginx/                        # nginx 設定（docker-compose.yml 中的 nginx 服務已註解）
docker-compose.yml
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 app starter 附帶的 MIT License。
