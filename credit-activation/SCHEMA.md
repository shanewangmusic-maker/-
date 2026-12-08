# 信用活化 試算紀錄 — JSON schema v3 (for CRM 規劃紀錄)

> 2026-12-07 20:30 v9（Shane：「都不要算已累積配息來做運用」）: **schema 仍是 v3，欄位名稱都沒變、沒拿掉，舊資料照樣能打開。**
> - `inputs.dividendMode` 一律寫 `"spend"`（**沒保單也是**）。讀到 `"accumulate"` 或沒有這欄都不報錯，一律照「配息每月先用」呈現。
> - `computed.retirement` 裡的數字**都不再含累積配息**：有保單 `merge` = 選擇一（總額 = 解約金＋自有＋信貸）、`keep` = 選擇二（總額 = 自有＋信貸＋保單退休預估）；沒保單 `ownOnly`（總額 = 自有資金）、`plan`（總額 = 自有＋信貸），另加 `monthlyUsable`／`usableFromAge`／`usableToAge`。`monthly` = 總額×配息率÷12（退休起每月配息）。`keepSpend.lessThanAccumulate` 保留欄位但改為 `null`（不再做累積對照）。`keepSpend`／`mergeSpend` 照舊。
> - 自動存檔時機不變（按試算成功、重試）。

> 2026-12-07 19:40 v8（Shane：「規劃統整只做配息先用的版本，不累積，也不用撥鈕」「變未來65歲配息」）: **schema 仍是 v3、`version: 3`，欄位都沒拿掉。**
> - 有保單時 `inputs.dividendMode` 一律寫 `"spend"`；讀到舊資料寫 `"accumulate"` 也照配息先用呈現，不報錯（存回去時會變成 `"spend"`）。沒保單維持 `"accumulate"`。
> - 規劃統整已**沒有**「配息先用／配息累積」撥鈕，所以「切換撥鈕就自動存」這個觸發點拿掉了；其他自動存檔時機（按試算成功、存檔失敗後按重試）不變。
> - `computed.retirement` 只**新增**一個欄位 `mergeSpend`（選擇一 解約合併的配息先用數字，格式同 `keepSpend`）；`merge`／`keep`（全部累積的數字）照舊保留，供參考。
> - 頁面／PPT 在退休年齡的大數字現在是「退休起每月配息」＝ `keepSpend.monthly`／`mergeSpend.monthly`，總額（`keepSpend.total`／`mergeSpend.total`）是輔助說明。

> 2026-12-07 19:30（Shane：配息先用）: schema `version` is now **3** = v2 + `inputs.dividendMode` + `computed.retirement.dividendMode` / `computed.retirement.keepSpend`. The kit writes 3 and reads 1, 2 and 3 from `#data=`.
> - `inputs.dividendMode`: `"spend"`（配息先用）| `"accumulate"`（配息累積）. **Optional on input**: when absent (all v1/v2 records), 有保單 → `"spend"`, 沒保單 → `"accumulate"`. 沒保單時一律 `"accumulate"`（even if `"spend"` is sent — spending the dividends would leave only the principal at retirement）. The kit always writes the effective value.
> - Old records stay valid. Note: an old record **with policies** now opens on 配息先用 (Shane's new default); the numbers in `inputs` are unchanged, only the 規劃統整 presentation differs.
> - （v8 起已取消撥鈕）CRM 嵌入：切換「配息先用／配息累積」會**直接自動存檔**（一次 `save`，跟按試算一樣；這是按鈕點擊，不會打斷注音）。如果數字改了還沒重按試算（狀態顯示「按試算後會自動存」），切換不會存，等按試算時一起存。

> 2026-12-07 18:30: schema `version` is now **2** (= v1 + `computed.method2Status`; `inputs` unchanged). The kit writes 2 (複製試算數字, embed auto-save) and reads both 1 and 2 from `#data=`. The CRM 嵌入說明 is at the end of this file.

> 2026-12-07: `computed.method2Monthly` now = 自有資金×配息率÷12 and `computed.method2Status` was added. `inputs` and the `#data=` link format are unchanged (still version 1; the kit always recomputes `computed` from `inputs`). The 試算圖表 what-if sliders are never written to this JSON.

Produced by the kit's 「複製試算數字」 button (and `window.__kitRecord()` in the page). Store the whole object; only `inputs` is needed to regenerate the deck — `computed` is a snapshot for display/search and is always recomputed by the page.

```json
{
  "type": "credit-activation",          // fixed
  "version": 3,                          // 3 since 2026-12-07 19:30 (dividendMode); kit reads 1–3
  "createdAt": "2026-12-07T07:46:28.692Z", // ISO-8601 UTC, informational (optional on input)
  "inputs": {
    "loan": 86,          // 信貸金額, 萬元 (number > 0)
    "own": 86,           // 自有資金, 萬元 (>= 0)
    "age": 30,           // 目前年齡, 歲
    "rate": 3,           // 信貸年利率, % (3 = 3%)
    "years": 7,          // 還款年數 (>= 1)
    "divRate": 8,        // 年化配息率, %
    "retireAge": 65,     // 預估退休年齡, 歲 (must be > age + years for a 規劃統整 page / PPT)
    "policies": [        // 原有保單; [] = 原有保單規劃 OFF → deck uses the 無保單 規劃統整 slide
      { "name": "",          // 保單名稱 (選填, string; shown on slide when exactly 1 policy)
        "surrender": 110,    // 還款結束時預估解約金, 萬元
        "retireValue": 567 } // 退休時預估值, 萬元
    ],
    "dividendMode": "spend" // v8: 有保單一律 "spend"（舊資料 "accumulate" 也照先用呈現）; 規劃統整: "spend" 配息先用 | "accumulate" 配息累積; optional (absent → 有保單 spend / 沒保單 accumulate)
  },
  "computed": {                 // all money in 元 (integers), snapshot only
    "unit": "元",
    "monthlyPayment": 11363,    // 信貸月付
    "monthlyDividend": 11467,   // (自有+信貸)×配息率÷12
    "monthlySelfPay": 0,        // max(0, 月付−配息)
    "saveMonthly": 10238,       // 方法一 自己存
    "method2Monthly": 5733,     // 方法二 每月 = 自有資金×配息率÷12 (changed 2026-12-07; was 信貸×配息率÷12)
    "method2RequiredReturnPct": 15.48, // 方法二 需年報酬: solve C·((1+m)^N−1)/m = 信貸金額, ×12 (nominal, monthly compounding)
                                // null = not applicable (自有 0 or 配息率 0); 0 = no extra return needed; 100 = needs > 100%/yr
    "method2Status": "ok",      // "ok" | "not-applicable" | "no-return-needed" | "over-100"
    "totalInvested": 1720000,
    "endAge": 37,
    "yearlyDividend": 137600,
    "stress": { "divRatePct": 6, "monthlyDividend": 8600, "monthlySelfPay": 2763, "principalAfterMinus20": 1376000 },
    "retirement": {             // variant "policy": merge (選擇一 解約合併, 配息累積) + keep (選擇二 保單續放)
      "variant": "policy", "retireAge": 65,
      "merge": { "total": 9136800, "monthly": 60912, "yearly": 730944 },
      "keep":  { "total": 11242800, "monthly": 74952, "yearly": 899424 },   // 選擇二 配息累積
      "dividendMode": "spend",  // v8: always "spend" with policies
      "keepSpend": {            // 選擇二 配息先用 (always computed, shown when dividendMode = "spend")
        "monthlyUsable": 11467,     // (自有+信貸)×配息率÷12, usable from endAge to retireAge — 不保證
        "usableFromAge": 37, "usableToAge": 65,
        "usableTotal": 3852800,     // monthlyUsable×12×(retireAge−endAge) (unrounded basis)
        "total": 7390000,           // at retireAge: (自有+信貸) + 保單退休預估合計
        "monthly": 49267, "yearly": 591200,   // total×配息率÷12 / ×1
        "lessThanAccumulate": 3852800        // keep.total − keepSpend.total = the dividends already used
      },
      "mergeSpend": {           // v8 選擇一 解約合併・配息先用 (added; merge above = 全部累積, kept for reference)
        "monthlyUsable": 18800,     // (解約金+自有+信貸)×配息率÷12, endAge→retireAge — 不保證
        "usableFromAge": 37, "usableToAge": 65, "usableTotal": 6316800,
        "total": 2820000,           // at retireAge = 本金 (配息已先用)
        "monthly": 18800, "yearly": 225600
      }
    },                          // variant "nopolicy": { dividendMode:"accumulate", ownOnly:{total,monthly,yearly}, plan:{total,monthly,yearly} }
    "warning": null             // "retire" when retireAge <= endAge
  }
}
```

(Comments above are documentation only — the real JSON has none.)

## Opening the kit pre-filled — `#data=` link (for 「開啟設計方案」)

`index.html#data=<base64url(UTF-8 JSON)>` — **hash only, never a query string**, so the numbers never reach any server (browsers do not send the `#…` part). The page reads `type`, `version` and `inputs` (anything else, e.g. `computed`, is ignored), fills the form incl. policies, and jumps to 規劃前. If the data is missing a required number, has the wrong `type`/`version`, or does not decode, it stays on the input page with a small notice 「連結裡的試算數字無法讀取…」 and the example numbers.

base64url = standard base64 of the UTF-8 bytes with `+`→`-`, `/`→`_`, trailing `=` removed (padding is also accepted).

```js
// encode (CRM side)
function kitLink(baseUrl, record) {            // record = the stored JSON object (or just {type,version,inputs})
  const json = JSON.stringify({ type: 'credit-activation', version: 3, inputs: record.inputs });   // version 1–3 all accepted
  const bytes = new TextEncoder().encode(json); // UTF-8 (policy names may be Chinese)
  let bin = ''; bytes.forEach(b => bin += String.fromCharCode(b));
  const b64url = btoa(bin).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
  return baseUrl + '#data=' + b64url;
}
// kitLink('https://…/index.html', rec) → 'https://…/index.html#data=eyJ0eXBlIjoiY3JlZGl0LWFjdGl2YXRpb24iLC…'

// decode (what the kit does)
function readKitHash(hash) {
  let s = hash.replace(/^#data=/, '').replace(/-/g, '+').replace(/_/g, '/');
  while (s.length % 4) s += '=';
  const bin = atob(s), u = Uint8Array.from(bin, c => c.charCodeAt(0));
  return JSON.parse(new TextDecoder('utf-8', { fatal: true }).decode(u));
}
```

Tested headless (see VERIFY.md): a link built with this encoder opens on 規劃前 with the right inputs and one Chinese-named policy; a corrupt link shows the notice. Keep links reasonably short (inputs only, ~200–400 chars).


---

## 在 CRM 裡嵌入（給 CRM工程師）— 2026-12-07 新增，19:00 改為自動存檔

> 2026-12-07 19:00 變更：嵌入模式**不再有「存到這位客戶」按鈕**。每次按「試算」成功算出結果，kit 自動送出 `save`（格式不變）。打字時不存；用 `#data=` 帶入上次數字開啟時不存；不是嵌入模式完全不存。只有存檔失敗／沒回應時才出現「重試」小連結。

把 kit 的 `index.html` 放在 CRM **同一個網站（同源）**，在「信用活化」卡片下方用 iframe 展開。手機佔滿寬度（已測 iframe 寬 360 / 370 / 410 / 430，無溢出）。**電腦版（2026-12-07 20:00 起）：iframe 佔卡片整張寬、16:9 橫框，見下方「五、電腦版 16:9」。**單獨雙擊開啟 `index.html` 的行為不變（範例 86／86、不存檔、不顯示存檔狀態）。

### 一、網址參數

| 網址 | 用途 |
|---|---|
| `index.html?embed=1&blank=1` | 新客戶：嵌入模式＋欄位全部空白（不帶 86／86 範例）。七個欄位（信貸金額、自有資金、目前年齡、信貸利率、還款年數、年化配息率、預估退休年齡）沒填齊時「試算」按鈕停用，下面提示「請先填好：…」。開啟原有保單時，保單的兩個金額也要填。 |
| `index.html?embed=1#data=<base64url>` | 已存過的客戶：帶入上次存的數字，直接跳到「規劃前」。格式同上一節（`version` 1、2、3 都可以；`inputs.dividendMode` 會一起帶入）。 |
| `index.html?embed=1&blank=1#data=…` | 也可以：**`#data=` 優先於空白模式**。資料壞掉時顯示「連結裡的試算數字無法讀取，請手動輸入。」並保持空白。 |
| `index.html?blank=1` | 不嵌入、只要空白表單。 |

`embed`、`blank` 放在 `?` 後面（不含客戶資料）；客戶數字只放在 `#data=`，瀏覽器不會把 `#` 後面送到伺服器。

### 二、kit 送給父頁的訊息（`window.parent.postMessage(msg, location.origin)`）

所有訊息都有 `source: 'credit-activation-kit'`。

| `action` | 內容 | 什麼時候 |
|---|---|---|
| `resize` | `{ height }`（px，整個試算頁的實際高度） | 高度變化時（換頁、展開保單、字型載入…），另每秒檢查一次，變動 ≥ 2px 才送 |
| `page` | `{ page, name }`，page 1 規劃前／2 規劃後／4 規劃統整／3 試算圖表 | 換頁時（父頁可把 iframe 頂端捲進畫面） |
| `save` | `{ payload }`，payload = 與 `#data=` 同一個 schema 的完整物件：`type`、`version: 3`、`createdAt`、`inputs`、`computed`，**不含姓名、電話** | **每次按「試算」成功算出結果時自動送出**；（v8 起規劃統整沒有撥鈕，不再有「切換就存」）（填寫中、換頁、拉滑桿、下載 PPT、用 `#data=` 開啟都不送）。失敗後按「重試」會再送一次目前的數字。 |

### 三、父頁回給 kit 的訊息（`iframe.contentWindow.postMessage(msg, location.origin)`）

| `action` | kit 顯示 |
|---|---|
| `saved` | 頁面下方、說明小字上方靠右的小字「已存 ✓」（綠色、不搶眼） |
| `save-error`（可加 `message`） | 小紅字顯示 message 或「沒有存到」，旁邊「重試」小連結 |
| （送出後 8 秒沒回覆） | 小紅字「沒有存到（CRM 沒有回應）」＋「重試」小連結 |

其他狀態：送出後等待回覆時顯示「存檔中…」；改了任何數字、還沒重按「試算」時顯示「按試算後會自動存」（這時不會送 `save`，避免打斷注音選字）。改了數字之後才收到的舊回覆會被忽略。「重試」是唯一的手動存檔入口。

kit 只接受 `e.source === window.parent` 且同源的訊息。

#### 客戶姓名（v12d，只用在下載 PPT 的檔名）

父頁 → kit：

```js
frame.contentWindow.postMessage({ type: 'client', name: '王小明' }, location.origin);
```

- 欄位：`type` 必填，固定字串 `'client'`；`name` 字串（客戶姓名）。**不需要** `source`、`action` 欄位（有也會被忽略）。
- 驗證跟 `saved`／`save-error` 一樣：只收 `e.source === window.parent` 且同源（`e.origin === location.origin`）的訊息；kit 自己或其他視窗送的會被忽略。
- 什麼時候送：iframe 每次 `load` 之後送一次（kit 換 `src` 重開、`#data=`／空白模式都要重送）。可以重送，最後一次為準；`name: ''` 或非字串 = 清掉姓名。
- kit 只把姓名放在記憶體（重新載入就沒了）：**不放進 `save` payload、不寫 localStorage／sessionStorage、不放網址**，schema v3 不變。
- 檔名：有姓名 → `王小明_信用活化規劃_YYYYMMDD.pptx`；沒有姓名 → `信用活化規劃_YYYYMMDD.pptx`（不會有開頭的底線）。YYYYMMDD = 下載當天台北日期。
- 姓名會先清理：拿掉 `\ / : * ? " < > |` 和控制字元、連續空白縮成一個、去頭尾空白與句點、最多 40 字。
- 舊 CRM 不送這個訊息也沒關係，檔名就是沒有姓名的版本。

### 四、父頁範例程式（完整可跑的版本見 `embed-demo.html`）

```html
<iframe id="kit" title="信用活化試算" allow="clipboard-write" scrolling="no"
        style="width:100%;max-width:430px;border:0;display:block;margin:0 auto;height:600px"></iframe>
<script>
const frame = document.getElementById('kit');
function b64url(obj){
  const bytes = new TextEncoder().encode(JSON.stringify(obj));
  let bin = ''; bytes.forEach(b => bin += String.fromCharCode(b));
  return btoa(bin).replace(/\+/g,'-').replace(/\//g,'_').replace(/=+$/,'');
}
// 展開：有存過就帶資料，沒有就空白
function openCreditKit(saved){            // saved = 這位客戶上次存的 payload，沒有就 null
  frame.src = saved
    ? 'credit-activation/index.html?embed=1#data=' + b64url({ type: saved.type, version: saved.version, inputs: saved.inputs })
    : 'credit-activation/index.html?embed=1&blank=1';
}
// v12d：每次 iframe 載入後把客戶姓名傳進去（只用在 PPT 檔名，kit 不存）
frame.addEventListener('load', () => {
  if (frame.src && frame.src !== 'about:blank')
    frame.contentWindow.postMessage({ type: 'client', name: currentClientName || '' }, location.origin);
});
window.addEventListener('message', e => {
  if (e.origin !== location.origin || e.source !== frame.contentWindow) return;
  const m = e.data || {};
  if (m.source !== 'credit-activation-kit') return;
  if (m.action === 'resize') frame.style.height = m.height + 'px';
  if (m.action === 'page') { const r = frame.getBoundingClientRect(); if (r.top < 0) window.scrollBy({ top: r.top - 8, behavior: 'smooth' }); }
  if (m.action === 'save') {
    saveToClientRecord(currentClientId, m.payload)          // CRM 自己的存檔（在 CRM 這邊對到客戶）
      .then(() => frame.contentWindow.postMessage({ action: 'saved' }, location.origin))
      .catch(err => frame.contentWindow.postMessage({ action: 'save-error', message: '存檔失敗：' + err.message }, location.origin));
  }
});
</script>
```

注意：
- 「下載 PPT」在 iframe 裡可以用。如果 iframe 加了 `sandbox`，要包含 `allow-scripts allow-same-origin allow-downloads`（另外「複製試算數字」需要 `allow="clipboard-write"`）。
- 用 `scrolling="no"`＋依 `resize` 調高度，頁面只會有父頁一條捲軸。
- 試算頁內的「拉拉看」滑桿只影響試算圖表，不會改到存檔或 PPT 的數字。

### 五、電腦版 16:9（2026-12-07 20:00 新增）

kit 自己判斷排法，CRM 不用傳參數：
- **iframe 寬度 ≥ 900px → 電腦版橫向排法**：左欄輸入（灰底，唯一可以捲的地方）、右欄分頁內容（規劃前 → 規劃後 → 規劃統整 → 試算圖表），整個畫面是 1280×720 的畫布等比例縮放到框寬，所以**高度永遠 = 寬度 × 9 ÷ 16**，裡面不會溢出、不會出現捲軸。
- **iframe 寬度 < 900px → 手機版**，跟之前完全一樣（自然高度，靠 `resize` 調高）。

框怎麼設：
```html
<iframe id="kit" title="信用活化試算" allow="clipboard-write" scrolling="no"
        style="width:100%;aspect-ratio:16/9;border:0;display:block"></iframe>
```
- `width:100%`：佔「信用活化」卡片整張寬（拿掉之前的 `max-width:430px`）。
- `aspect-ratio:16/9`：kit 還沒載入前先有正確的高度，不會跳動。
- `resize` 處理**照舊保留**（`frame.style.height = m.height + 'px'`）：電腦版送來的 height 就是 寬 × 9/16（例：寬 1392 → 783、1232 → 693、1872 → 1053、976 → 549），跟 aspect-ratio 一致；卡片窄到 < 900px 時 kit 自動換回手機版、送自然高度。
- `save`／`resize`／`page` 訊息、`source:'credit-activation-kit'`、schema v3、自動存檔時機**都沒變**，父頁程式不用改，只改框的 style。
- 不要用 `transform` 縮放 iframe（kit 自己會縮放）。

電腦版的行為差異（給測試參考）：按「試算」前右欄顯示說明；按「試算」後右欄跳到「規劃前」並自動存檔；之後改左欄數字，右欄保留上一次結果，左欄底部出現金色小字「數字改了，按「試算」更新右邊畫面。」，這時不存檔，重按「試算」才更新並存檔。「已存 ✓」在右欄下方靠左。
