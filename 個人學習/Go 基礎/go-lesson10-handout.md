# Go 第 10 課講義：net/http、JSON

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson10/main.go` 與 `go-basics/exercise10/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson10`（示範模式）或 `go run ./lesson10 serve`（真的開伺服器）

## 這一課要學會什麼

1. 用 struct tag 控制 JSON 欄位，在 struct 和 JSON 之間轉換。
2. 寫 handler：讀參數、讀 body、回傳狀態碼和 JSON。
3. 用 `http.NewServeMux` 註冊「方法 + 路徑」的路由。
4. 多個請求共用資料時上鎖。
5. 用 `httptest` 測 API，用 `curl.exe` 打真的伺服器。

nas-doc-search 階段 1 的 `GET /files`，就是把 SQLite 裡的檔案清單轉成 JSON 回傳。之後的 `POST /search` 也是同樣的寫法。

## 為什麼這樣設計

Python 寫 API 通常會裝 Flask 或 FastAPI。Go 的標準庫 `net/http` 就能直接上線，Go 1.22 起路由也支援方法和路徑參數，小專案不需要框架。

| | Flask | Go |
|---|---|---|
| 註冊路由 | `@app.get("/files")` | `mux.HandleFunc("GET /files", handler)` |
| 查詢參數 | `request.args.get("ext")` | `r.URL.Query().Get("ext")` |
| 路徑參數 | 函式參數 `id` | `r.PathValue("id")` |
| 讀 JSON body | `request.get_json()` | `json.NewDecoder(r.Body).Decode(&req)` |
| 回傳 JSON | `return jsonify(x), 200` | 設 header、狀態碼，再寫入 `w` |

最大的差別在最後一列：Flask 用 `return` 回傳內容，Go 是把內容**寫進 `w`**，handler 本身沒有回傳值。

## 1. JSON 與 struct tag

```go
type File struct {
	ID      int       `json:"id"`
	Path    string    `json:"path"`
	Size    int64     `json:"size"`
	ModTime time.Time `json:"mod_time"`
	Hash    string    `json:"hash,omitempty"`
	secret  string
}
```

型別後面反引號裡的文字叫 struct tag。`json:"mod_time"` 的意思是「轉成 JSON 時，這個欄位叫 `mod_time`」。

- 沒寫 tag，JSON 的名稱就是欄位名稱，例如 `Path`。
- `omitempty`：值是零值時不輸出這個欄位。注意它對 `time.Time` 沒有作用。
- **小寫開頭的欄位不會出現在 JSON**。`encoding/json` 是另一個 package，看不到未匯出的欄位（第 7 課）。

tag 的格式要很準確，`json:"id"` 的冒號前後不能有空格，寫錯不會編譯失敗，只是沒有效果。`go vet` 會抓出來。

### struct 轉 JSON：Marshal

```go
f := File{ID: 9, Path: "a.pdf", Size: 10, secret: "看不到"}
b, err := json.Marshal(f) // Python：json.dumps(...)
if err != nil {
	return err
}
fmt.Println(string(b))
// {"id":9,"path":"a.pdf","size":10,"mod_time":"0001-01-01T00:00:00Z"}
```

結果是 `[]byte`，印出來要先轉 `string`。`hash` 是空字串所以被省略，`secret` 是小寫所以沒有出現。想要排版過的 JSON 用 `json.MarshalIndent(f, "", "  ")`。

### JSON 轉 struct：Unmarshal

```go
var back File
input := `{"id": 7, "path": "b.md", "size": 99, "unknown": "會被忽略"}`
if err := json.Unmarshal([]byte(input), &back); err != nil {
	return err
}
```

- 要傳 `&back`，它才改得到你的變數（第 5 課）。忘了 `&` 會得到錯誤，不會寫入。
- JSON 多出來的欄位會被忽略，缺少的欄位維持零值。
- 型別不合會回傳錯誤，例如 `size` 給了字串。

## 2. handler 的樣子

```go
func (s *server) listFiles(w http.ResponseWriter, r *http.Request) {
	// ...
}
```

- `r` 是收到的請求，從這裡讀東西。
- `w` 是要送出的回應，把東西寫進去。`http.ResponseWriter` 是一個 interface（第 6 課），所以測試時可以換成假的。

handler 寫成 `server` 的 method，就能用到 `s.files` 這些共用資料，不需要全域變數。

## 3. 回傳 JSON

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		log.Println("寫出 JSON 失敗：", err)
	}
}
```

**順序固定是 header → 狀態碼 → 內容。** HTTP 回應就是照這個順序送出的，一旦開始寫內容，前面就不能改了。先寫內容的話，狀態碼會自動變成 200，之後再 `WriteHeader(400)` 沒有作用，log 會出現 `superfluous response.WriteHeader call`。

`json.NewEncoder(w).Encode(v)` 直接把 JSON 寫進 `w`，不用先存成變數，結尾會多一個換行。參數型別用 `any`，因為要能接受各種資料。

常用的狀態碼：

| 常數 | 數字 | 用在 |
|---|---|---|
| `http.StatusOK` | 200 | 成功 |
| `http.StatusCreated` | 201 | 建立成功 |
| `http.StatusBadRequest` | 400 | 使用者給的資料有問題 |
| `http.StatusNotFound` | 404 | 找不到 |
| `http.StatusInternalServerError` | 500 | 伺服器自己出錯 |

## 4. 讀取請求的資料

### 查詢參數：/files?ext=.pdf

```go
ext := r.URL.Query().Get("ext") // 沒有這個參數時是 ""
out := []File{}
for _, f := range s.files {
	if ext == "" || strings.HasSuffix(strings.ToLower(f.Path), ext) {
		out = append(out, f)
	}
}
writeJSON(w, http.StatusOK, out)
```

這裡用 `out := []File{}`，不是 `var out []File`。兩者長度都是 0，但轉成 JSON 時前者是 `[]`，後者（nil slice）是 `null`。前端拿到 `null` 去跑迴圈會出錯，所以列表 API 要回傳 `[]`。

### 路徑參數：/files/2

```go
id, err := strconv.Atoi(r.PathValue("id")) // Python：int("2")
if err != nil {
	writeJSON(w, http.StatusBadRequest, map[string]string{"error": "id 必須是數字"})
	return
}
```

`PathValue` 拿到的是字串，用 `strconv.Atoi` 轉成 `int`，不是數字時會回傳錯誤。

**寫完錯誤回應一定要 `return`。** `writeJSON` 只是寫入內容，不會結束 handler。少了 `return` 會繼續往下跑，把第二份內容接在後面。這和第 2 課的 guard clause 是同一件事。

### JSON body

```go
var req struct {
	Path string `json:"path"`
	Size int64  `json:"size"`
}
if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
	writeJSON(w, http.StatusBadRequest, map[string]string{"error": "JSON 格式錯誤：" + err.Error()})
	return
}
if req.Path == "" {
	writeJSON(w, http.StatusBadRequest, map[string]string{"error": "path 不能是空的"})
	return
}
```

只列出允許使用者填的欄位，不直接用 `File` 去接，使用者就沒辦法自己指定 `id`。JSON 少了 `path` 不會報錯，只會得到空字串，所以必填欄位要自己檢查。

## 5. 路由

```go
func (s *server) routes() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /files", s.listFiles)
	mux.HandleFunc("GET /files/{id}", s.getFile)
	mux.HandleFunc("POST /files", s.createFile)
	return mux
}
```

- 格式是 `"方法 路徑"`，中間一個空格。
- `s.listFiles` 後面沒有括號，傳的是函式本身，不是呼叫結果（第 4 課「函式也是值」）。
- 沒有符合的路徑，自動回傳 404。路徑符合但方法不對，例如 `DELETE /files`，自動回傳 405。

## 6. 共用資料要上鎖

每個請求都在自己的 goroutine 裡執行。兩個人同時新增檔案，就是兩個 goroutine 同時改 `s.files`，所以 `server` 裡放一個 `Mutex`：

```go
type server struct {
	mu     sync.Mutex
	files  []File
	nextID int
}

s.mu.Lock()
f := File{ID: s.nextID, Path: req.Path, Size: req.Size}
s.nextID++
s.files = append(s.files, f)
s.mu.Unlock()
```

讀取也要鎖，因為可能剛好有人在寫。method 都用 pointer receiver，大家才會共用同一把鎖。

## 7. 啟動伺服器

```go
log.Fatal(http.ListenAndServe(":8080", s.routes()))
```

`ListenAndServe` 會一直執行，只有出錯才會返回，例如 port 已經被占用。`log.Fatal` 會印出錯誤並結束程式。

`":8080"` 會接受這台電腦所有網路介面的連線，只想自己連就寫 `"localhost:8080"`。

`os.Args` 是命令列參數，像 Python 的 `sys.argv`。`go run ./lesson10 serve` 的 `os.Args[1]` 就是 `serve`。

開伺服器：

```powershell
go run ./lesson10 serve
```

另開一個 PowerShell 視窗測試，要寫 `curl.exe`：

```powershell
curl.exe http://localhost:8080/files
```

```powershell
curl.exe http://localhost:8080/files/2
```

```powershell
curl.exe -X POST http://localhost:8080/files -H "Content-Type: application/json" -d '{"path":"new.md","size":10}'
```

最後一行是 PowerShell 7 的寫法。Windows PowerShell 5.1 裡，JSON 的雙引號要寫成 `\"`。

## 8. 發請求與 httptest

範例的示範模式用 `httptest.NewServer` 開一個臨時伺服器，自己打自己：

```go
ts := httptest.NewServer(s.routes())
defer ts.Close()

resp, err := http.Get(ts.URL + "/files")
if err != nil {
	return err
}
defer resp.Body.Close()
data, err := io.ReadAll(resp.Body)
if err != nil {
	return err
}
fmt.Println(resp.StatusCode, string(data))
```

- `ts.URL` 是自動分配的位址，不用擔心 port 衝突。
- `resp.Body` 用完一定要關，和檔案一樣：先檢查 `err`，再 `defer`。
- **狀態碼 404 或 500 時 `err` 仍然是 `nil`**。`err` 只代表連線有沒有成功，成功與否要自己看 `resp.StatusCode`。
- `http.Get` 只能發 GET。其他方法用 `http.NewRequest` 加 `http.DefaultClient.Do`，範例的 `call` 就是這樣寫。
- `http.Get` 預設沒有 timeout。專案呼叫 embedding API 時，要自己建立 `http.Client{Timeout: ...}`。

## 常見坑

1. **JSON 是 `{}` 或少欄位**：欄位是小寫開頭。
2. **寫完錯誤回應沒有 `return`**：回應變成兩份內容接在一起。
3. **先寫內容才設狀態碼或 header**：設定無效。
4. **空清單變成 `null`**：用 `[]File{}` 或 `make([]File, 0)`。
5. **`Unmarshal`、`Decode` 忘了 `&`**：回傳錯誤，資料沒有寫入。
6. **共用資料沒上鎖**：平常看不出來，同時有多個請求時才出錯。
7. **只檢查 `err`，沒看 `StatusCode`**：把錯誤頁面當成資料處理。
8. **改了程式沒重開伺服器**：Go 是編譯後執行，要按 `Ctrl+C` 再重新 `go run`。

## 練習 exercise10（只給思路，不給解答）

寫 `GET /files` 和 `GET /stats` 兩支 API，用 `httptest` 自己打自己。

1. **先處理 tag**：`File` 和 `Stats` 的 JSON 名稱照題目。加完 tag 可以先 `json.Marshal` 印一次確認。
2. **`writeJSON`**：先自己寫，再和第 3 節對照順序。
3. **`/files`**：沒給 `ext` 時回傳全部。這題的 `File` 已經有 `Ext` 欄位，可以直接比對。
4. **`/stats`**：走訪一次 `files`，同時算出總大小和各副檔名數量（第 3 課的 map 計數）。
5. **`main`**：把「發請求、印結果」抽成一個函式，四個路徑用迴圈跑。
6. 這題的 `files` 只有讀、沒有寫，想一想需不需要鎖。

預期輸出：

```text
GET /files?ext=.pdf → 200 [{"path":"docs/規格書.pdf","size":2048,"ext":".pdf"},{"path":"docs/報價單.pdf","size":4096,"ext":".pdf"}]
GET /files?ext=.docx → 200 []
GET /stats → 200 {"count":4,"total_size":6328,"by_ext":{".md":1,".pdf":2,".txt":1}}
GET /nope → 404 404 page not found
```

檢查點：

- 第 2 行是 `[]` 不是 `null`。
- `by_ext` 的順序是固定的，因為 `encoding/json` 輸出 map 時會依 key 排序，不用自己處理。
- 最後一行的第一個 404 是狀態碼，後面的 `404 page not found` 是預設的回應內容。

```powershell
go run ./exercise10
go vet ./...
gofmt -l .
```

## 自我檢查

1. 為什麼小寫欄位不會出現在 JSON？
2. `[]File{}` 和 `var out []File` 轉成 JSON 有什麼不同？
3. header、狀態碼、內容的順序為什麼重要？
4. 寫完錯誤回應後少了 `return` 會怎樣？
5. handler 為什麼需要 Mutex？
6. `http.Get` 遇到 404 時，`err` 是什麼？

## 一句話總結

handler 從 `r` 讀、往 `w` 寫，JSON 靠 struct tag 對應；寫完錯誤要 `return`，共用資料要上鎖。下一課：testing。
