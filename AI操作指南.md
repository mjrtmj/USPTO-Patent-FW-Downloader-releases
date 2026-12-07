# USPTO 審查卷宗下載器 — AI 操作指南（uspto-fw-cli）

版本: v0.5.2

本文件是給 **AI 代理**（Claude、ChatGPT、Codex、Copilot…）讀的操作合約。
使用者只要把這份文件整份交給 AI，AI 就能透過命令列下載美國專利案的
IFW 審查卷宗（Image File Wrapper）PDF。人類使用者請看 `使用說明.md`。

---

## 1. 你（AI）在操作什麼

- `uspto-fw-cli.exe` 與視窗版 `USPTO審查卷宗下載器.exe` 在同一個資料夾，
  共用同一份 `config.json`（USPTO API key）與預設輸出資料夾 `output\`。
- 安裝版預設位置：`%LOCALAPPDATA%\Programs\USPTO審查卷宗下載器\uspto-fw-cli.exe`。
  安裝時若勾選「加入 PATH」，任何目錄直接打 `uspto-fw-cli` 即可。
- 免安裝版：解壓資料夾內的 `uspto-fw-cli.exe`。
- 資料來源是 USPTO Open Data Portal（ODP）API，需要使用者自己的免費 API key。
  key 由使用者先在視窗版「設定」填好，或設環境變數 `USPTO_ODP_API_KEY`。
  **你不需要也不應該知道 key**：不要要求使用者把 key 貼給你，也不要自己猜或產生 key。
  所有輸出、log、錯誤訊息都已遮蔽 key（見第 9 節）。

## 2. 一律加 `--json`

```
uspto-fw-cli --json <子命令> [參數]
```

- `--json` 放在子命令前或後都可以（`uspto-fw-cli download 15887842 --json` 同義）。
- stdout **只有一個 JSON 物件**（UTF-8）；進度與記錄訊息全部走 stderr，可忽略。
  這條合約涵蓋一切：用法錯誤（`kind: usage`）、`--version`、`--help`、非預期例外（`kind: internal`）。
- 每個物件都有 `ok`（布林）、`cmd`（子命令名；用法錯誤且無法判定時為 `null`）、`version`（工具版本）。
- 失敗時另有 `kind`（錯誤類別）、`error`（說明文字）、`retry`（重試政策，見第 5 節）。
- exit code：
  - `0` 成功（`ok: true`）
  - `1` 遠端或執行失敗：`auth` / `rate_limited` / `not_found` / `network` / `download_incomplete` / `merge_failed` / `odp` / `partial` / `internal`
  - `2` 本機就能判定、可修正後再試：`usage` / `config` / `invalid_number` / `input_file`

## 3. 子命令

| 子命令 | 用途 | 打 API | 寫檔 |
|---|---|---|---|
| `reference` | 印出全部參數、預設值、狀態值、錯誤類別與對應動作、規則、exit code | 否（離線） | 否 |
| `normalize <號碼>` | 只做號碼正規化（看工具怎麼判讀你給的號碼） | 否（離線） | 否 |
| `list <號碼>` | 解析案號並列出卷宗文件清單（日期、代碼、方向、頁數、類別），不下載 | 是（2–4 次） | 否 |
| `download <號碼>` | 下載單案卷宗全部文件 PDF | 是（每件文件 1 次） | 是 |
| `batch <清單檔>` | 批次下載多案（清單檔每行一筆） | 是 | 是 |

**建議流程：先 `reference` 一次記住合約 → `list` 看文件數 → 依文件數估時間（第 7 節）再 `download`。**

### 號碼格式（四種都收，大小寫、空白、逗號、全形字都容忍）

| 類型 | 例子 | 說明 |
|---|---|---|
| 專利號 | `US10845468B2`、`10845468`、`10,845,468`、`RE45123`、`D912345` | 自動查詢換成申請號 |
| 申請號 | `15/887,842`、`15887842` | 直接查卷宗 |
| 公開號 | `US20180172806A1`、`2018/0172806`、`US 2018/0172806 A1` | 未附 kind code 時依 A1 → A9 → A2 依序試 |
| PCT 申請號 | `PCT/US2016/019088` | 視為美國國家階段申請號 |

**8 位裸數字有歧義**：預設當專利號，但 10/11/12 開頭也可能是 2008–2013 年的申請號。
工具會在 `notes` 提醒；若結果是 `not_found`，可加 `--type application` 再試一次。

### 參數

| 參數 | 適用 | 預設 | 說明 |
|---|---|---|---|
| `--type` | `normalize`／`list`／`download` | `auto` | 強制判型：`auto` / `application` / `patent` / `publication` |
| `--merge` | `download`／`batch` | 不合併 | 下載後另外合併成一份帶書籤的 `{申請號}_全卷.pdf` |
| `--out DIR` | `download`／`batch` | 程式資料夾旁的 `output\` | 輸出根目錄；每案在其下建子資料夾。相對路徑以**你執行指令時的目前目錄**為準；另一個磁碟的磁碟相對路徑（如目前在 D 槽時寫 `C:work`，少了 `\`）無法這樣解析，會被拒絕（`kind: usage`），請用完整路徑 |
| `--config PATH` | `list`／`download`／`batch` | 程式資料夾的 `config.json` | 一般不需要；相對路徑同上；指到不存在的檔 → `kind: config` |
| `-v`／`--verbose` | `list`／`download`／`batch` | 關 | 詳細記錄（走 stderr） |

- 號碼格式在讀設定之前就先檢查：格式錯一律回 `invalid_number`（不需要 key），不會先報 `config`。
- 參數名不接受縮寫（`--jso`、`--mer` 都是用法錯誤），請照全名打。
- `batch` 一律自動判型（沒有 `--type`）；要強制判型請逐案用 `download --type`。
- `list` 不寫檔，所以**沒有** `--out`。
- 強烈建議 `download`／`batch` 都給 `--out`，指到使用者指定的工作資料夾，事後才找得到檔案。

### batch 清單檔

- UTF-8 文字檔（記事本存的 UTF-8 BOM 也可以），**請一行一筆**；`#` 開頭為註解行，空行略過。
- 每行會先**整行**當成一個號碼解讀（這樣 `US 2018/0172806 A1`、`10 845 468` 這類含空白的寫法才讀得對）；
  整行讀不通時才用逗號、分號、空白切成多筆。因此兩個號碼寫在同一行，可能被併成另一個號碼
  （例如 `1234, 5678` 變成專利號 12345678、`2018, 0172806` 變成公開號 US20180172806A1）——
  一行一筆就不會有這個問題。含逗號或分號的行若被整行當成一個號碼，該案 `notes` 會有警示
  （逗號後面接 3 位數字的會先當成千分位移除，例如 `20180172,806`，這種不會有警示）。
  四種號碼可混貼；重複的號碼自動略過。
- 無法辨識的行不會中止批次，會列在 `invalid_lines`。

## 4. 輸出 JSON 形狀

`--version`
```json
{"ok": true, "cmd": "version", "version": "0.5.0"}
```

`--help`（`for` 是子命令名，頂層說明時為 `null`；`usage` 是給人看的文字）
```json
{"ok": true, "cmd": "help", "version": "0.5.0", "for": "download", "usage": "…", "hint": "…"}
```

`normalize`
```json
{"ok": true, "cmd": "normalize", "version": "0.5.0",
 "raw": "US 2018/0172806", "value": "US20180172806A1", "number_type": "publication",
 "needs_lookup": true, "notes": ["…"], "alt_values": ["US20180172806A9", "US20180172806A2"]}
```

`list`
```json
{"ok": true, "cmd": "list", "version": "0.5.0",
 "input_raw": "US10845468B2", "app_no": "15887842", "status": "success",
 "case_meta": {"app_no": "15887842", "title": "…", "status": "Patented Case",
               "filing_date": "2018-02-02", "patent_number": "10845468",
               "publication_number": "US20180172806A1", "applicant": "…", "inventor": "…"},
 "notes": [], "n_documents": 61,
 "documents": [{"document_identifier": "KH3UCIULLDFLYX5", "document_code": "CTNF",
                "description": "Non-Final Rejection", "official_date": "20201104",
                "direction": "OUTGOING", "direction_label": "發", "category": "OA 核駁",
                "page_count": 18, "mime_types": ["PDF"]}]}
```
`case_meta` 可能為 `null`（書目查詢降級時），此時 `notes` 會說明。

`download`（`ok` 為 true 當且僅當 `status` 為 `success`，且給了 `--merge` 時全卷有產出）
```json
{"ok": true, "cmd": "download", "version": "0.5.0",
 "input_raw": "15887842", "app_no": "15887842", "status": "success",
 "case_meta": {"…": "同 list"}, "n_documents": 61,
 "counts": {"success": 59, "unavailable": 2},
 "output_dir": "D:\\work\\uspto\\15887842_SYSTEM AND METHOD F",
 "files": [{"app_no": "15887842", "document_identifier": "…", "document_code": "CTNF",
            "description": "Non-Final Rejection", "status": "success",
            "output_file": "D:\\work\\uspto\\15887842_…\\20201104_CTNF_發_Non-Final Rejection.pdf",
            "file_size": 123456, "elapsed_seconds": 1.8, "error_reason": null}],
 "error_reason": null, "notes": ["2 件文件官方端無法提供,已略過;…"],
 "merge_report": null, "merge_error": null}
```
- `merge_report`／`merge_error` 只在給了 `--merge` 時有意義：合併成功時 `merge_report` 有
  `output_file`（全卷 PDF 路徑）等資訊、`merge_error` 為 `null`；全卷沒產出時 `merge_error` 說明原因
  （合併失敗、沒有可合併的檔案、或案件本身沒下載完）。案件下載成功但全卷沒產出 → `ok: false`、
  `kind: "merge_failed"`（個別 PDF 都在）。沒給 `--merge` 時兩者皆為 `null`。
- 失敗時（`ok: false`）形狀相同，另加 `kind`、`error`、`retry`；已下載的部分照樣列在 `files`。

`batch`
```json
{"ok": false, "cmd": "batch", "version": "0.5.0",
 "kind": "partial", "retry": "per_case", "error": "…",
 "list_file": "D:\\work\\cases.txt",
 "summary": {"cases": 5, "by_status": {"success": 3, "not_found": 1, "network_error": 1},
             "invalid_lines": 1},
 "stopped": null,
 "cases": [{"input_raw": "15/887842", "app_no": "15887842", "status": "success",
            "kind": null, "retry": null, "error": null,
            "output_dir": "…", "n_documents": 61, "counts": {"success": 61},
            "notes": [], "merge_report": null, "merge_error": null}],
 "invalid_lines": [{"token": "abc", "error": "…"}]}
```
- 全部案件 `success`（給了 `--merge` 時全卷也都有產出）且沒有 `invalid_lines` 時 `ok: true`（無 `kind`）。
  案件下載成功但全卷沒產出的，該案 `kind` 為 `merge_failed`、`merge_error` 說明原因。
- `stopped` 為 `"auth"` 或 `"rate_limited"` 時表示批次中途被停下，後面的案件 `status` 為
  `cancelled`、`kind` 為 `not_run`；此時頂層 `kind` 就是 `stopped` 的值。
- 每案的完整文件明細不在 batch 輸出裡，請讀該案 `output_dir` 下的 `case_info.json`。

`reference`：`ok`、`cmd`、`version`，以及 `commands`（每個子命令的參數、預設值、是否打 API／寫檔）、
`number_formats`、`type_choices`、`defaults`、`error_kinds`（每個 kind 的 `exit`、`retry`、`action`）、
`retry_values`、`exit_codes`、`case_status`、`file_status`、`rules`、`output_layout`、`env`、`masking`。

錯誤物件（任何子命令）：`ok: false`、`cmd`、`version`、`kind`、`error`、`retry`；
`usage` 類另有 `usage` 文字；`list`／`download` 的案件層失敗另帶該案已知欄位。

## 5. 錯誤 `kind` 與你該怎麼做

`retry` 欄位的值：`never`（不要重試，回報使用者）、`after_fix`（修正指令或輸入後可再試）、
`later`（稍後重跑同一指令；下載會自動續傳）、`per_case`（批次：看各案的 `kind`）。

| kind | exit | retry | 意思 | 你該做的事 |
|---|---|---|---|---|
| `usage` | 2 | `after_fix` | 子命令或參數不對；或 `--out` 路徑含疑似金鑰字串 | 看 `error` 與 `usage` 修正後再試 |
| `config` | 2 | `never` | 沒有 API key、`config.json` 壞掉、設定檔把 API 端點（`base_url`／`download_base`）指到 USPTO 官方以外的主機（只接受 `https://api.uspto.gov/` 開頭；為保護 key，不會連線），或設定檔／`USPTO_FW_OUTPUT_DIR` 指定的輸出資料夾含疑似金鑰字串 | 停下來請使用者在視窗版「設定」填 key（或設 `USPTO_ODP_API_KEY`），或刪掉設定檔裡的端點欄位。**不要**猜、產生或索取 key，也**不要**自己改端點 |
| `invalid_number` | 2 | `after_fix` | 號碼格式無法辨識 | 修正格式；不確定時先用 `normalize` 確認 |
| `input_file` | 2 | `after_fix` | batch 清單檔讀不到、不是 UTF-8、或沒有任何有效號碼 | 修正清單檔 |
| `auth` | 1 | `never` | API key 遭 USPTO 拒絕（錯誤、過期或未啟用） | **立刻停止，絕對不要重試**；batch 會自動中止整批。回報使用者到 account.uspto.gov 確認 key |
| `rate_limited` | 1 | `later` | USPTO 流量限制：工具已自動等 30 秒重試一次仍被限流，已暫停 | **不要立刻重打**。至少等 5 分鐘再重跑同一指令（已完成的會跳過）；連續兩次仍 `rate_limited` 就停下回報使用者 |
| `not_found` | 1 | `after_fix` | 查無此案：號碼打錯、尚未公開、或約 2001 年以前的舊案（ODP 沒有卷宗） | 同一輸入不要重試。檢查號碼；8 位裸數字可加 `--type application` 再試一次 |
| `network` | 1 | `later` | 連線失敗、逾時、USPTO 端 5xx | 等 1 分鐘後重試一次；仍失敗就回報 |
| `download_incomplete` | 1 | `later` | 案件解析成功，但有部分文件下載失敗（其餘已存檔） | 重跑同一指令一次（只補缺的）；同樣的檔仍失敗就把 `files[].error_reason` 回報使用者 |
| `merge_failed` | 1 | `later` | 給了 `--merge`：個別 PDF 都已下載完成，但全卷 PDF 沒產出 | 常見原因：上一份全卷 PDF 還開在閱讀器裡被鎖住、記憶體不足（約需下載總大小 × 2.5）、或沒有可合併的檔案。排除後重跑同一指令（已下載的會跳過，只重做合併）；仍失敗就把 `merge_error` 回報使用者 |
| `odp` | 1 | `never` | 其他 API 錯誤或回應格式異常（可能是 USPTO 改了 API） | 回報 `error` 原文 |
| `partial` | 1 | `per_case` | batch 有案件未成功，或清單有無效行 | 依 `cases[].kind` 各自處理；`invalid_lines` 修正後可另跑 |
| `internal` | 1 | `never` | 程式內部錯誤 | 回報 `error` 原文 |
| `not_run`（僅出現在 `cases[]`） | — | `later` | batch 中途被停下，此案未執行 | 排除 `stopped` 的原因後重跑同一 batch |

## 6. 狀態值

案件層 `status`：

| 值 | 意思 |
|---|---|
| `success` | 本案所有拿得到的文件都已在資料夾（含先前已下載而跳過的） |
| `not_found` | 查無此案 |
| `invalid_number` | 號碼格式錯誤 |
| `network_error` | 網路錯誤（可重試） |
| `rate_limited` | 被限流暫停 |
| `error` | 其他錯誤（含 key 遭拒、部分文件失敗；看 `kind`） |
| `cancelled` | 未執行（batch 被中止） |

文件層 `files[].status`：

| 值 | 意思 |
|---|---|
| `success` | 本次下載完成 |
| `skipped` | 檔案先前已存在，跳過（續傳） |
| `unavailable` | 官方端無此文件（ODP 清單列了但下載端點沒有）。**正常現象，不算失敗**，重跑結果相同，不必重試 |
| `network_error` | 網路錯誤，重跑會補 |
| `rate_limited` | 被限流，重跑會補 |
| `error` | 其他錯誤，看 `error_reason` |
| `cancelled` | 因中止而未下載 |

## 7. 流量紀律與耗時（必須遵守）

- 工具內建**每秒最多 1 次**呼叫（含下載），這是 USPTO 官方規範，你不需要自己 sleep。
- **不要同時執行兩個以上的 `uspto-fw-cli`**（也不要同時開視窗版下載）：節流是各行程各自計算，
  並行會觸發 429 限流。多案請用一次 `batch`。
- 遇到 429 時工具會自動等 30 秒重試一次；仍被限流才回 `rate_limited`，見第 5 節。
- **耗時**：下載時間約為「文件數 × 1～6 秒」，大案單檔也大。實測 61 件約 1 分鐘；
  688 件約 70 分鐘、2.2 GB。請先 `list` 看 `n_documents`，依此設定你的指令逾時，
  或改成背景執行。
- **中斷是安全的**：被逾時砍掉或中途停止後，重跑同一指令會跳過已存在的檔案（`skipped`）續傳。
- 不要為了「確認一下」重複下載同一案；檔案都在 `output_dir`，先讀那裡。

## 8. 輸出位置與檔案

```
<--out 指定的資料夾，或程式資料夾旁的 output\>
└─ 15887842_SYSTEM AND METHOD F\        ← 申請號_發明名稱（截 20 字）
   ├─ 20180214_TRNA_收_Transmittal.pdf  ← 日期_文件代碼_方向_說明（截 40 字）
   ├─ 20191106_CTNF_發_Non-Final Rejection.pdf
   ├─ …
   ├─ 15887842_全卷.pdf                 ← 給了 --merge 才有
   ├─ case_info.json                    ← 書目與文件清單快照（含每件下載狀態）
   └─ download_log.jsonl                ← 下載稽核紀錄（含工具版本）
```

- 方向：`收` 申請人送件、`發` 官方發文、`內` 局內部文件。同日同代碼同說明的第二件起加 `-2`、`-3`。
- 常用文件代碼：`CTNF` 非最終核駁、`CTFR` 最終核駁、`NOA` 核准通知、`REM` 答辯、`CLM` 請求項、
  `SPEC` 說明書、`IDS` 資訊揭露。`list` 的 `category` 欄位已依代碼歸類（OA 核駁／答辯修正／
  申請文件／IDS 引證／核准領證／其他）。

## 9. 輸出遮蔽

- 為防 API key 外洩，所有輸出都經過遮蔽：已知的 key，以及任何
  **連續 24 個以上、至少含一個英文字母的英數字串**（不論前後緊鄰什麼字元）會整段換成 `***`。
- 遮蔽範圍：你輸入內容的回聲（號碼、路徑）、錯誤訊息、本機路徑（`output_dir`、`files[].output_file` 等）、
  stderr 的進度與記錄。書目內容（`case_meta`、`documents[].description`、`files[].description`）
  只遮已知 key，不做形狀遮蔽，以免誤傷。
- 寫到磁碟的東西（資料夾名、檔名、`case_info.json`、`download_log.jsonl`）一律精確遮蔽已知 key。
- 有任何欄位被遮過時，物件帶 `"redacted": true`。看到 `***` 是遮蔽，不是資料損壞；
  若路徑被遮，請用你自己給的 `--out` 推算位置，或直接列該資料夾。
- `--out` 你打的路徑文字若含上述字串會被直接拒絕（`kind: usage`），請換路徑；
  合法但很長的英數資料夾名（如 `PatentDownloadsWorkspace2026`）也會被擋，這是憑證保護的代價。

## 10. 已知資料特性（不是 bug）

- 涵蓋範圍：已公開的美國申請案，約 2001 年以後。未公開案、更早的舊案查不到（`not_found`）。
- 公開號查詢以每案「最早一次公開」為準，所以明打 `A9`／`A2` 時工具也會改試 `A1`。
- ODP 的文件清單偶爾會列出下載端點根本沒有的文件，這些標為 `unavailable`，
  不影響案件 `success`，也不阻擋全卷合併。
- 日期一律 `YYYYMMDD` 字串（`case_meta.filing_date` 例外，為 ISO 日期原樣）。

## 11. 範例

```
uspto-fw-cli --json reference
uspto-fw-cli --json normalize "US 2018/0172806 A1"
uspto-fw-cli --json list US10845468B2
uspto-fw-cli --json download US10845468B2 --out D:\patent-work\uspto
uspto-fw-cli --json download 12345678 --type application --merge --out D:\patent-work\uspto
uspto-fw-cli --json batch D:\patent-work\cases.txt --merge --out D:\patent-work\uspto
uspto-fw-cli --json --version
```

原始碼版同義：在專案根目錄執行 `python cli_launcher.py --json …`（或 `python -m fw_downloader --json …`）。
