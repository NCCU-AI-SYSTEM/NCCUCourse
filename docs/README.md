# NCCUCourse 文件

> 最後確認：2026/12/06，對照 `origin/main`（`53fa92af`，PR #3 合併後；之後 main 沒有新 commit）。
> 文件與程式不一致時，以程式為準，並請更新本文件。

課程資料爬蟲：從政大的公開課程 API 與課程大綱頁，抓下一個學期的全部課程，存成 SQLite。
整個選課助理的課程資料都從這裡開始。

---

## 摘要

選課助理能查到什麼課、課綱寫了什麼，取決於這裡抓得完不完整、大綱解析得對不對。

| 項目 | 115-1 實測（commit `d8dcbf70`、`36c41140` 的說明，2026/08） |
|---|---|
| 涵蓋率 | 2,925 門：教務處公布的 2,923 門全部抓到，另有 2 門外語能力檢定只在 API 上有 |
| 抓取方式 | 依學院、系所分類逐層查詢，再對照教務處公布的課程清單補抓漏掉的課 |
| 大綱 | 依大綱頁的段落標題自動建立欄位，學校新增段落時不必改程式 |
| 沒有大綱頁的課 | 72 門；爬取時就辨識出校方的佔位頁，不再當成抓取失敗重試 |

與課程檢索的關係：正式環境的檢索（CourseLangChain `SEARCH_BACKEND=v4`）在 CourseDataPrep 從大綱抽出結構化資料
（評分、每週進度、先修），並把課程文字轉成 e5 向量；舊路徑（`SEARCH_BACKEND=legacy`，只在回滾時用）的 BM25 文字
與切塊向量也來自課程目標、課程簡介、每週進度、評量方式、指定書目這五個欄位。
這裡漏抓一門課，檢索就找不到它；大綱段落放錯欄位，檢索就會用錯的內容比對。

## 在系統中的位置

```mermaid
flowchart LR
    API["政大課程 API<br/>與大綱頁"] --> NC["NCCUCourse<br/>課程爬蟲"]
    NC -->|"SQLite（例如 1151.db）"| DP["CourseDataPrep<br/>建索引、出資料包"]
    DP -->|"data.sql.gz + contract.yaml"| BE["CourseLangChain<br/>後端與對話 agent"]
    BE -->|"SSE / REST"| FE["CourseLangChain-frontend<br/>網頁介面"]
    classDef here fill:#fde68a,stroke:#b45309,stroke-width:2px;
    class NC here;
```

---

## 開發者指南

### 安裝與設定

```sh
uv sync
```

需要 Python 3.12 以上（`pyproject.toml`）。依賴以 `pyproject.toml` 與 `uv.lock` 為準；`requirement.txt` 是舊清單，
少了 `pyyaml`、`odfpy`、`pdfplumber`，照它安裝跑不起來。

學期設定在 [`config.yaml`](../config.yaml)，不在 `.env`。`target` 是正在處理的學期（現為 115-1），
`crawl.semesters` 是課程 API 提供的學期（1011 到 1151）。`.env` 只放 iNCCU 帳密（`STUDENTID`、`STUDENTPWD`），
只有 `--teacher` 需要登入。`.env` 不可 commit。

### 執行

```sh
# 只抓 config.yaml target 那一學期的課程（最常用，不需要登入）
OPENSSL_CONF=openssl.conf uv run python main.py --course --fast --db 1151.db
```

遇到 SSL 錯誤時要帶 `OPENSSL_CONF=openssl.conf`。

各旗標抓哪些學期、打哪些網址、要不要登入，`config.yaml` 各區段與三份由 `data/` 推得的學期清單，
輔助腳本，以及四張表的欄位，都寫在 [`SPECS.md`](../SPECS.md)（英文）。本文件不重複，只記兩件容易弄錯的事：
`--teacher` 一律用 `target` 學期、不受 `--fast` 影響，而且會清空帳號原本的 iNCCU 追蹤清單、不會加回去；`--rate` 一律跑 `crawl.semesters` 全部學期，最慢。

輸出的 `COURSE` 表一門課在一個分類下一列，主鍵 `(id, dp1, dp2, dp3)`，同一門課屬於多個分類時會有多列；
CourseDataPrep 建 BM25 索引時另設代理鍵 `pk`，原因就是這個。大綱段落七個固定欄位之外，學校新增的段落會自動建成 `detail_` 開頭的欄位。

### 主要檔案

| 檔案 | 內容 |
|---|---|
| `main.py` | 入口與命令列參數 |
| `config.py`、`config.yaml`、`constant.py` | 學期與常數 |
| `fetcher.py` | HTTP 請求（含重試與逾時） |
| `fetchDescription.py` | 大綱頁解析 |
| `courseList.py` | 讀教務處公布的課程清單（`data/course_list/`），補抓分類查詢漏掉的課 |
| `backfill_syllabus.py` | 補抓大綱失敗的課 |
| `DB.py` | SQLite 存取與欄位建立 |
| `User.py` | iNCCU 登入（`--teacher` 用） |
| `fetch_remain.py`、`fetchRate.py`、`fetchResult.py` | 餘額、評價、選課結果 |
| `import_pe_ge_results.py` | 把教務處通識與體育的選課結果 PDF 匯入 `RESULT` |
| `translateRate.py` | 用 Google 翻譯評價；`main.py` 裡的呼叫已註解掉，目前不用 |

### 交給下一步

把產出的 `.db` 交給 CourseDataPrep：`uv run python -m prep.release build --source <檔名>.db`。
CourseDataPrep 依它自己 `contract.yaml` 的學期（目前 115-1）建資料，`target` 要抓同一學期。

### 已知問題

- `Dockerfile` 的 prod 階段執行 `python -m src.workflow.main`，本 repo 沒有這個模組；開發用的 `docker-compose.dev.yml` 只起一個 dev 容器。
- 分類查詢在結構上會漏課（不屬於任何系所，或系所組合沒有列舉到），目前靠教務處課程清單補齊；
  學校改變清單格式時要注意。

## 相關文件

- [根目錄 README](../README.md)、[SPECS.md](../SPECS.md)（旗標、端點、資料表的完整規格）
- [CourseDataPrep 文件](https://github.com/NCCU-AI-SYSTEM/CourseDataPrep/blob/main/docs/README.md)：爬下來的資料怎麼變成檢索資料
- [課程檢索（CourseLangChain/docs/RETRIEVAL.md）](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/blob/main/docs/RETRIEVAL.md)
