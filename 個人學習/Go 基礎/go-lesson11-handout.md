# Go 第 11 課講義：testing

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson11/`（`main.go`、`chunk.go`、`chunk_test.go`）與 `go-basics/exercise11/main.go`
> 執行測試：在 `go-basics` 目錄下 `go test -v ./lesson11`

## 這一課要學會什麼

1. 寫出 `go test` 能執行的測試。
2. 用 table-driven test 和 `t.Run` 一次測很多種輸入。
3. 分清楚 `t.Errorf` 和 `t.Fatalf`。
4. 測試錯誤路徑和 HTTP handler。
5. 看懂失敗訊息、覆蓋率和 benchmark。

在 nas-doc-search 裡，切 chunk、判斷副檔名這類函式用 table-driven test；`GET /files` 用 `httptest` 測；檢查搜尋有沒有找到正確文件的評估工具，也會用 `go test` 跑。

## 為什麼這樣設計

| | pytest | Go |
|---|---|---|
| 安裝 | 要另外裝 | 內建在 `go` 指令 |
| 檔名 | `test_chunk.py` | `chunk_test.go` |
| 函式 | `def test_chunk():` | `func TestChunk(t *testing.T)` |
| 判斷 | `assert got == want` | `if got != want { t.Errorf(...) }` |
| 多筆測資 | `@pytest.mark.parametrize` | 表格 + `for` + `t.Run` |

Go 刻意沒有 `assert`，要你用一般的 `if`，並自己寫清楚「得到什麼、預期什麼」。多打幾個字，換來一看就懂的失敗訊息。

## 1. 最基本的測試

測試檔和被測的程式放在同一個資料夾，檔名以 `_test.go` 結尾：

```go
package main

import "testing"

func TestIsSupported_PDF(t *testing.T) {
	if !IsSupported("規格書.PDF") {
		t.Errorf("IsSupported(%q) = false，預期 true", "規格書.PDF")
	}
}
```

三個規則：

- 檔名結尾是 `_test.go`。`go run` 和 `go build` 會忽略它。
- 函式名稱是 `Test` 加上**大寫開頭**的名稱。寫成 `Testchunk` 不會被當成測試，`go vet` 會提醒。
- 參數固定是 `t *testing.T`。

沒有呼叫 `t.Errorf` 或 `t.Fatalf` 就算通過，不需要回傳什麼。

測試檔和程式屬於同一個 package，所以小寫的函式也測得到。

### 一個 package 可以有很多檔案

`lesson11` 把程式拆成 `main.go` 和 `chunk.go`，兩個都是 `package main`，可以直接互相使用。執行時要用資料夾：

```powershell
go run ./lesson11
```

寫成 `go run ./lesson11/main.go` 只會編譯那一個檔案，結果是 `undefined: Chunk`。

## 2. table-driven test

把「輸入和預期結果」列成表格，用一個迴圈跑完：

```go
func TestIsSupported(t *testing.T) {
	tests := []struct {
		path string
		want bool
	}{
		{"a.pdf", true},
		{"b.DOCX", true},
		{"logo.png", false},
		{"沒有副檔名", false},
		{".pdf.bak", false},
	}
	for _, tt := range tests {
		t.Run(tt.path, func(t *testing.T) {
			if got := IsSupported(tt.path); got != tt.want {
				t.Errorf("IsSupported(%q) = %v，預期 %v", tt.path, got, tt.want)
			}
		})
	}
}
```

- 表格就是第 4 課看過的匿名 struct 清單。慣例上實際結果叫 `got`、預期結果叫 `want`、每一筆叫 `tt`。
- 要多測一種情況，加一行就好。
- `t.Run(名稱, 函式)` 會開一個子測試。失敗時看得到是哪一筆，其他筆照樣跑完。
- 輸入本身看不出在測什麼時，多加一個 `name` 欄位，例如「剛好整除」「空字串」。

### 測資怎麼挑

bug 常常出現在邊界。以 `Chunk` 為例，表格涵蓋了這幾種：

| 種類 | 例子 |
|---|---|
| 正常情況 | 4 個字、每 2 個一組，剛好整除 |
| 邊界 | 5 個字、每 2 個一組，最後一塊比較短 |
| 比預期大 | size 比字數大 |
| 空的 | 空字串 |
| 不合法 | size 是 0 或負數 |

判斷式裡有 `<`、`<=` 這類比較時，**剛好等於、少 1、多 1** 都值得測。

預期結果要從規格推出來，不要先跑程式再把輸出貼進表格，那樣只會證明「程式和自己一樣」。

## 3. t.Errorf 與 t.Fatalf

| | 記錄失敗 | 之後 |
|---|---|---|
| `t.Errorf` | 是 | 繼續跑這個測試 |
| `t.Fatalf` | 是 | 立刻停止這個測試 |

```go
got, err := Chunk(tt.text, tt.size)
if err != nil {
	t.Fatalf("Chunk(%q, %d) 回傳錯誤：%v", tt.text, tt.size, err)
}
if !slices.EqualFunc(got, tt.want, slices.Equal) {
	t.Errorf("Chunk(%q, %d) = %v，預期 %v", tt.text, tt.size, got, tt.want)
}
```

已經出錯時 `got` 沒有意義，繼續比對只會多一堆雜訊，所以用 `Fatalf`。平常用 `Errorf`，一次看到所有問題。

在 `t.Run` 裡面，`Fatalf` 只會停止目前這筆子測試，其他筆不受影響。

### 比較 slice

slice 不能用 `==` 比較。一維用 `slices.Equal(a, b)`，二維用上面的 `slices.EqualFunc`，意思是「每一個元素都用 `slices.Equal` 比」。

`slices.Equal` 把 nil slice 和空 slice 視為相等，所以「空字串」那筆的 `want` 寫 `nil` 就可以。

## 4. 測試錯誤路徑

該失敗的時候有沒有失敗，也是規格的一部分：

```go
func TestChunk_BadSize(t *testing.T) {
	for _, size := range []int{0, -1} {
		_, err := Chunk("a b c", size)
		if !errors.Is(err, ErrBadSize) {
			t.Errorf("Chunk(size=%d) 的錯誤 = %v，預期 ErrBadSize", size, err)
		}
	}
}
```

用 `errors.Is` 比對種類，不要比對訊息字串。之後改文字，測試也不會跟著壞。

## 5. 測試 HTTP handler

```go
func TestHealthHandler(t *testing.T) {
	req := httptest.NewRequest("GET", "/health", nil)
	rec := httptest.NewRecorder()

	healthHandler(rec, req)

	if rec.Code != http.StatusOK {
		t.Errorf("狀態碼 = %d，預期 %d", rec.Code, http.StatusOK)
	}
	if got := rec.Body.String(); got != "ok" {
		t.Errorf("body = %q，預期 %q", got, "ok")
	}
}
```

handler 只是一個函式，準備好兩個參數就能直接呼叫。`NewRecorder` 是假的 `ResponseWriter`，會記下你寫了什麼，不用真的開伺服器。

| | 用途 |
|---|---|
| `httptest.NewRecorder` | 直接呼叫一個 handler，不經過路由 |
| `httptest.NewServer`（第 10 課） | 開臨時伺服器，連路由和真的 HTTP 請求一起測 |

## 6. 執行測試

| 指令 | 做什麼 |
|---|---|
| `go test ./lesson11` | 跑測試，只顯示結果 |
| `go test -v ./lesson11` | 列出每一個測試 |
| `go test -run TestChunk -v ./lesson11` | 只跑名稱符合的測試 |
| `go test -cover ./lesson11` | 顯示覆蓋率 |
| `go test -bench . ./lesson11` | 另外跑 benchmark |
| `go test ./...` | 跑整個 module 的測試 |

`-run` 比對的是名稱的一部分，所以 `-run TestChunk` 也會跑到 `TestChunk_BadSize`。只想跑剛好叫 `TestChunk` 的，寫 `-run '^TestChunk$'`。只跑其中一筆子測試，用 `/` 接名稱：`-run '^TestChunk$/空字串'`。

### 看懂結果

假設 `add(1, 2)` 的實作寫錯了，失敗時會像這樣：

```text
--- FAIL: TestAdd (0.00s)
    --- FAIL: TestAdd/two (0.00s)
        add_test.go:10: add(1, 2) = -1，預期 3
FAIL
```

從裡面往外看：哪一筆（`two`）、哪一行（`add_test.go:10`）、得到什麼、預期什麼。訊息裡有輸入值，不用打開程式就知道怎麼重現。

其他常見的輸出：

- `ok ... (cached)`：程式沒改過，直接用上次的結果。要強制重跑就加 `-count=1`。
- `[no test files]`：這個資料夾沒有測試檔，不是錯誤。

### 覆蓋率

`lesson11` 的覆蓋率是 63.2%，意思是測試執行時，有 63.2% 的敘述被跑到。沒跑到的是 `main`，它只負責印東西，通常不寫測試。

覆蓋率用來找「哪裡完全沒測到」。100% 也不代表沒有 bug，因為有跑到不等於有檢查對不對。想看是哪幾行沒測到，依序執行：

```powershell
go test '-coverprofile=cover.out' ./lesson11
```

```powershell
go tool cover '-html=cover.out'
```

第二個指令會開瀏覽器，沒測到的會標成紅色。看完把 `cover.out` 刪掉，不要 commit。

## 7. benchmark：量效能

```go
func BenchmarkChunk(b *testing.B) {
	text := "地端 AI 文件 搜尋 把 文件 切成 小塊 再 做 向量化"
	for b.Loop() { // Go 1.24+
		_, _ = Chunk(text, 3)
	}
}
```

函式名稱以 `Benchmark` 開頭，參數是 `*testing.B`，`b.Loop()` 會自動決定要跑幾次，作用像 Python 的 `timeit`。輸出類似這樣：

```text
BenchmarkChunk-12    3451768    350.8 ns/op
```

跑了約 345 萬次，平均每次約 351 奈秒。數字會因電腦和當下負載而不同，要比較就在同一台電腦上多跑幾次。

這裡用 `_` 丟掉錯誤是例外，因為只量速度，對錯已經由其他測試檢查。

## 常見坑

1. **檔名不是 `_test.go` 結尾**：測試完全不會跑。
2. **測試檔的 `package` 寫錯**：和被測的程式放同一個資料夾，就寫同一個名稱。
3. **失敗訊息只寫「錯了」**：至少要有輸入、得到什麼、預期什麼。
4. **`got` 和 `want` 寫反**：會往錯的方向找 bug。
5. **只測正常情況**：邊界和錯誤路徑才是 bug 常出現的地方。
6. **測試依賴 map 的順序或目前時間**：時好時壞。先排序，或把時間當參數傳入。
7. **測試失敗就改測試**：先回頭看規格，確認是程式錯還是測試錯。
8. **測試要用檔案時寫到固定路徑**：改用 `t.TempDir()`，它會給一個暫存資料夾，測試結束自動刪除。

## 練習 exercise11（只給思路，不給解答）

`HumanSize` 和 `NormalizePath` 其中一個藏了 bug。照規格寫測試，讓測試告訴你在哪裡。

1. **先不要讀實作找 bug**，只看題目的規格。
2. **從一筆開始**：建立 `main_test.go`，先寫一個能通過的案例，確定 `go test` 有跑到它，再改成表格。
3. **`TestHumanSize`**：規格的 6 個例子全部放進去。想想它們各自落在哪個區間、哪些是邊界。
4. **`TestNormalizePath`**：3 個例子加上至少 1 個自己想的，例如混用多種規則的路徑。含 `\` 的字串用反引號寫比較清楚。
5. **看到失敗後**：先讀訊息的「得到」和「預期」，推測是哪個判斷出錯，再去看程式。
6. **修好後全部重跑**，確認沒有弄壞其他案例。

訊息格式可以用：`t.Errorf("HumanSize(%d) = %q，預期 %q", tt.n, got, tt.want)`

檢查點：第一次跑應該要有測試失敗。如果全部通過，先檢查 6 個例子是不是都放進去了。

```powershell
go test -v ./exercise11
go test -cover ./exercise11
go vet ./...
gofmt -l .
```

## 自我檢查

1. `go test` 怎麼知道哪些函式是測試？
2. table-driven test 有什麼好處？`t.Run` 多做了什麼？
3. 什麼時候用 `t.Fatalf`，什麼時候用 `t.Errorf`？
4. 為什麼預期結果不能直接複製程式的輸出？
5. 覆蓋率 100% 代表沒有 bug 嗎？
6. `httptest.NewRecorder` 和 `httptest.NewServer` 差在哪？

## 一句話總結

測試是一般的 Go 函式：列表格、跑迴圈、用 `if` 比對、寫清楚得到什麼和預期什麼。11 課到這裡結束，下一步是 nas-doc-search 階段 1：掃描資料夾存進 SQLite、用 fsnotify 監控、提供 `GET /files` API。
