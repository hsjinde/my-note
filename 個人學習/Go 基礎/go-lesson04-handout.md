# Go 第 4 課講義：函式、多回傳值、error 處理

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson04/main.go` 與 `go-basics/exercise04/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson04`

## 這一課要學會什麼

1. 寫基本函式，看懂「參數型別在名字後面、回傳型別在最後」的簽名格式。
2. 用多回傳值一次交回多個結果，並用 `_` 丟掉不需要的值。
3. 理解 Go 的核心觀念：**錯誤是普通回傳值，不是例外**。
4. 定義 sentinel error、用 `%w` 包裝錯誤、用 `errors.Is` 判斷錯誤種類。
5. 可變參數、`defer`、函式當值。

## 核心觀念：錯誤是值，不是例外

| | Python | Go |
|---|---|---|
| 失敗方式 | `raise` 丟例外，往上飛 | 回傳 `error` 值 |
| 看簽名知道會失敗嗎 | 看不出來 | 最後一個回傳值是 `error` 就知道 |
| 呼叫端責任 | 沒接住就整支掛掉 | 當場決定：處理、略過、或往上回傳 |
| 代價 | 錯誤路徑藏起來 | 滿地 `if err != nil`，但路徑一目瞭然 |

在 nas-doc-search 裡，讀檔、解析 PDF、寫 SQLite、呼叫 embedding API 全部可能失敗。專案規範「錯誤一律處理」：每個 `err` 都要 return 出去或記 log，**不能丟掉**。

**鐵則：成功回傳「結果 + `nil`」，失敗回傳「零值 + 錯誤」。**

`error` 是 Go 內建的型別，零值是 `nil`，代表「沒有錯誤」。所以檢查失敗就是寫 `if err != nil`。

把 `error` 放在最後一個回傳值是 Go 的慣例，編譯器不會強制，但標準庫和大家的程式都這樣寫，看到簽名就知道去哪裡找錯誤。

## 1. 基本函式

參數型別寫在名字後面，回傳型別寫在括號後面：

```go
// Python: def human_size(n: int) -> str:
func humanSize(n int64) string {
	const mb = 1024 * 1024
	return fmt.Sprintf("%.2f MB", float64(n)/mb)
}
```

- `fmt.Sprintf` 和 `Printf` 的格式寫法一樣，差別是它不印出來，而是**回傳字串**。
- `float64(n)` 是第 1 課的型別轉換，Go 不會自動幫你轉。
- `int64` 是固定 64 位元的整數，標準庫回報檔案大小用的就是它。`int` 和 `int64` 是不同型別，兩種變數不能直接相加，要先轉成同一種。
- 沒有回傳值的函式，括號後面不寫型別，例如 `func main()`。
- 有回傳值的函式，每一條路徑都要 `return`，漏掉會編譯失敗（missing return）。Python 會默默回傳 `None`，Go 不會。
- 相鄰參數型別相同時可以合寫：`func add(a, b int) int`。
- 函式寫在 `main` 外面，順序不重要，寫在 `main` 後面也呼叫得到。

範例裡的 `2_048_000` 就是 `2048000`，底線只是方便閱讀，Python 也有這個寫法。

## 2. 多回傳值

Python 回傳 tuple，Go 直接支援。簽名寫兩個回傳型別，`return` 用逗號分開：

```go
func splitName(path string) (string, string) {
	ext := filepath.Ext(path)
	stem := strings.TrimSuffix(filepath.Base(path), ext)
	return stem, strings.ToLower(ext)
}

stem, ext := splitName("docs/規格書.PDF") // stem="規格書", ext=".pdf"
_, onlyExt := splitName("notes/待辦.md")  // 不需要的值用 _ 丟掉
```

用到的兩個工具：`filepath.Base` 去掉資料夾，只留檔名（`docs/規格書.PDF` → `規格書.PDF`）；`strings.TrimSuffix` 去掉結尾的指定文字。去掉副檔名要用原本的 `.PDF`，所以轉小寫留到最後 `return` 才做。

回傳幾個值就要接幾個，用不到的也要用 `_` 佔位。

`_` 代表「我知道有這個值，但故意不用」，編譯器不會抱怨宣告了沒使用。
但 **error 絕對不能用 `_` 丟掉**，那等於把失敗吞掉，之後出問題沒線索。

## 3. Sentinel error

Sentinel error 是事先定義好、可以拿來比對的錯誤，一個變數代表一種錯誤。`errors.New` 用一段文字建立錯誤。慣例：變數名以 `Err` 開頭；英文訊息小寫開頭、結尾不加標點（因為之後還會接前後文）。

```go
var (
	ErrEmpty       = errors.New("檔案是空的")
	ErrTooLarge    = errors.New("檔案太大")
	ErrUnsupported = errors.New("不支援的格式")
)
```

`var ( ... )` 是把多個宣告放在一起，和 `import ( ... )` 同樣的寫法。它們寫在函式外面，整個 package 的函式都能用，所以這裡用 `var`，不能用 `:=`。

為什麼要事先定義？之後判斷錯誤種類時比對的是**變數本身**，不是訊息字串。字串改一個字就比對失敗，變數不會。對應到 Python，就像先定義 `class TooLarge(Exception)`，再用型別去接。

## 4. 會失敗的函式：最後一個回傳值是 error

```go
func pickExtractor(path string, size int64) (string, error) {
	const maxSize = 50 * 1024 * 1024
	if size == 0 {
		return "", ErrEmpty
	}
	if size > maxSize {
		return "", fmt.Errorf("%s（%s）：%w", path, humanSize(size), ErrTooLarge)
	}

	_, ext := splitName(path)
	switch ext {
	case ".pdf":
		return "PDF 解析器", nil
	case ".docx":
		return "Word 解析器", nil
	case ".txt", ".md":
		return "純文字解析器", nil
	}
	return "", fmt.Errorf("%s：%w", path, ErrUnsupported)
}
```

檢查順序有意義：先大小（空檔 → 太大），再格式。同一個檔案可能同時符合兩種錯誤，先檢查到的先回報。
例如 0 bytes 的 `logo.png` 同時是空檔也是不支援的格式，照這個順序會回報 `ErrEmpty`；順序對調就會回報 `ErrUnsupported`。

### `%w` 是關鍵

- `fmt.Errorf` 會依格式建立一個新的錯誤。`fmt.Errorf("...：%w", err)` 加上前後文（哪個檔案、多大），同時**包住**原本的錯誤，保留它的身分。
- 之後用 `errors.Is` 檢查，還是認得出它本質上是哪種錯誤。
- 如果用 `%v`，只是把文字抄過去，身分丟了，`errors.Is` 就認不出來。
- 記法：**要保留身分用 `%w`，只是顯示文字才用 `%v`**。對應 Python 的 `raise ... from e`。

兩種寫法印出來的文字一樣，差別只在能不能認出來：

```go
a := fmt.Errorf("a.pdf：%w", ErrTooLarge)
b := fmt.Errorf("a.pdf：%v", ErrTooLarge)

fmt.Println(a)                         // a.pdf：檔案太大
fmt.Println(b)                         // a.pdf：檔案太大
fmt.Println(errors.Is(a, ErrTooLarge)) // true
fmt.Println(errors.Is(b, ErrTooLarge)) // false
fmt.Println(a == ErrTooLarge)          // false，包過之後是新的錯誤，不能用 ==
```

如果錯誤不需要被分類，只是要帶入數字或文字，`fmt.Errorf` 不加 `%w` 也可以，例如 `fmt.Errorf("頁數不正確：%d", n)`。

## 5. 錯誤往上傳與分類處理

自己處理不了，就加前後文回傳給呼叫者，一層一層包，訊息越來越完整：

```go
func processFile(path string, size int64) error {
	extractor, err := pickExtractor(path, size)
	if err != nil {
		return fmt.Errorf("處理失敗：%w", err)
	}
	fmt.Printf("  %s → 使用 %s\n", path, extractor)
	return nil
}
```

範例的檔案清單用了還沒教過的寫法：

```go
files := []struct {
	path string
	size int64
}{
	{"docs/規格書.pdf", 1_000_000},
	{"docs/空白.docx", 0},
}
```

這是一個 slice，每個元素把「路徑」和「大小」綁在一起，用 `f.path`、`f.size` 取值。有點像 Python 的 `[("docs/規格書.pdf", 1000000), ...]`，只是每個欄位有名字和型別。struct 第 5 課會細講，練習 04 的 `files` 也是這個形式，現在會取值就夠了。

呼叫端節奏：**呼叫 → 立刻檢查 `err` → 決定去向**。用 `errors.Is` 分類（對應 Python 的 `except TooLarge:`），不要比對訊息字串：

```go
if err := processFile(f.path, f.size); err != nil {
	fmt.Println("  ❌", err)
	switch {
	case errors.Is(err, ErrEmpty):
		fmt.Println("     → 空檔案，直接略過")
	case errors.Is(err, ErrTooLarge):
		fmt.Println("     → 太大，記到 log 等人工處理")
	case errors.Is(err, ErrUnsupported):
		fmt.Println("     → 格式不支援，略過")
	}
}
```

輸出（節錄失敗的部分）：

```text
  ❌ 處理失敗：檔案是空的
     → 空檔案，直接略過
  ❌ 處理失敗：video/demo.pdf（80.00 MB）：檔案太大
     → 太大，記到 log 等人工處理
```

第二個錯誤包了兩層，`errors.Is` 還是認得出 `ErrTooLarge`。第一個看不出是哪個檔案，因為 `pickExtractor` 直接 `return "", ErrEmpty`，沒有把路徑包進去。練習 04 要求每種錯誤都帶路徑，這樣就看得出是哪個檔案。

### 兩種接法怎麼選

```go
// 只有 error，或結果只在 if/else 裡用到
if err := processFile(path, size); err != nil {
	return err
}

// 結果後面還要用：分兩行寫
extractor, err := pickExtractor(path, size)
if err != nil {
	return err
}
fmt.Println(extractor)
```

第一種寫法的變數離開 if 就消失（第 2 課），所以後面還要用結果時選第二種。

同一個函式裡常常連續出現 `a, err := ...`、`b, err := ...`，這不算重複宣告。只要 `:=` 左邊至少有一個新變數就能編譯，已經存在的 `err` 會直接被更新。

## 6. 可變參數

`...int64` 跟 Python 的 `*args` 一樣，可以傳任意個，在函式裡它就是一個 `[]int64`。可變參數只能放在最後一個。`fmt.Println` 能接受任意個參數，用的就是這個寫法：

```go
func sumSizes(sizes ...int64) int64 {
	var total int64
	for _, s := range sizes {
		total += s
	}
	return total
}

sumSizes(100, 200, 300)        // 600
sizes := []int64{1, 2, 3}
sumSizes(sizes...)             // 把 slice 展開，像 Python 的 f(*sizes)
```

## 7. named return + defer

`defer`：先登記，等函式結束前才執行，中途 `return` 或 panic 也會執行，像 Python 的 `try/finally`。常用來關檔案、關資料庫連線、解鎖。收尾緊跟在取得資源之後寫，就不會忘記，之後中間多了幾個 `return` 也都顧得到。

```go
func countdown() (result string) {
	defer fmt.Println("  （defer：函式要結束了）")
	result = "倒數完成"
	return // named return 可以裸 return，但只建議用在很短的函式
}
```

執行順序：`result` 先被設成「倒數完成」，函式真正返回呼叫端之前，defer 登記的那句先印出來，所以畫面上會先看到 defer 的訊息，呼叫端之後才印出「倒數完成」。

`(result string)` 是 named return：回傳值先取好名字，一進函式就是一個零值變數，`return` 後面不寫東西就回傳它目前的值。長函式不要用這種裸 `return`，讀的人看不出回傳什麼。

defer 還有兩個規則：

```go
x := 1
defer fmt.Println("第一個登記，x =", x) // 參數在登記時就算好，印 1
defer fmt.Println("第二個登記")
x = 9
// 函式結束時依序印出：
// 第二個登記
// 第一個登記，x = 1
```

多個 defer 是**後登記的先執行**，參數在**登記當下**就決定。

開檔案時要先檢查 `err`，再 `defer` 關檔，因為開檔失敗就沒有檔案可以關。第 8 課會實際用到。

## 8. 函式也是值

函式可以存進變數、當參數傳，跟 Python 的 lambda 概念相通，但型別寫清楚：

```go
isDoc := func(path string) bool {
	_, ext := splitName(path)
	return ext == ".pdf" || ext == ".docx"
}
isDoc("a.PDF") // true
isDoc("b.png") // false
```

`func(path string) bool` 就是 `isDoc` 的型別。上面這種沒有名字的函式叫匿名函式，和 lambda 不同的是它可以寫很多行。

當參數傳的時候，把這個型別寫在參數後面：

```go
func countMatch(paths []string, match func(path string) bool) int {
	n := 0
	for _, p := range paths {
		if match(p) {
			n++
		}
	}
	return n
}

countMatch([]string{"a.PDF", "b.png"}, isDoc) // 1，傳的是 isDoc，不是 isDoc()
```

之後學 interface、`filepath.WalkDir`、goroutine 都會再遇到。

## 常見坑

1. **把 error 丟進 `_`，或根本沒接**：失敗被吞掉，出事沒線索。單獨一行 `processFile(path, size)` 沒接回傳值也能編譯，`go vet` 不會提醒，要自己注意。error 只有三種去向：處理、記 log、往上回傳。
2. **用 `%v` 包裝錯誤**：身分丟失，`errors.Is` 認不出來。要保留身分一律 `%w`。
3. **比對錯誤訊息字串**：`err.Error() == "檔案太大"` 很脆弱。判斷種類用 `errors.Is(err, ErrTooLarge)`。
4. **用 `==` 比對包過的錯誤**：`%w` 包過之後 `err == ErrTooLarge` 是 `false`，一律用 `errors.Is`。
5. **檢查順序亂排**：同一個輸入可能同時觸發兩種錯誤，順序決定回報哪一種，要照規格排。
6. **忘了失敗時回傳零值**：`return "", err`，不要回傳半成品結果讓呼叫端誤用。
7. **還沒檢查 `err` 就用結果**：失敗時拿到的是零值，不是真正的結果。

## 練習 exercise04（只給思路，不給解答）

### 題目 1：`checkFile(path string, size int64) error`

1. 用 `errors.New` 定義 `ErrHidden`、`ErrEmpty`、`ErrTooLarge`。
2. 檢查順序照題目：檔名（不含資料夾）以 `.` 開頭 → 空檔 → 超過 10 MB（上限用 `const` 定義）。
3. 回傳錯誤時用 `fmt.Errorf` + `%w` 把路徑包進去，例如「docs/.DS_Store：隱藏檔」。
4. `main` 裡跑過 files：通過印 ✅、失敗印 ❌，用 `errors.Is` 統計三種錯誤各幾個。
5. 提示工具：`filepath.Base`、`strings.HasPrefix`。

### 題目 2：`splitChunks(words []string, size int) ([][]string, error)`

1. 把 words 每 size 個切成一組（第 3 課的 chunk 迴圈）。
2. `size <= 0` 時回傳 `nil` 和錯誤，訊息裡的數字用 `%d` 帶入。
3. `main` 分別用 `size = 3` 和 `size = 0` 呼叫，成功印結果、失敗印錯誤，兩條路徑都要走到。

`[][]string` 是「slice 的 slice」，外層每個元素都是一個 `[]string`，像 Python 的 `list[list[str]]`。一樣可以 `append`，加進去的是一整組。

骨架裡的 `_, _ = files, words` 只是讓還沒寫完的程式能編譯，開始寫之後就刪掉。

### 預期輸出

```text
✅ docs/規格書.pdf
❌ docs/.DS_Store：隱藏檔
❌ notes/空白.md：檔案是空的
❌ video/錄影.mp4：檔案太大
✅ notes/待辦.md
通過 2 個；隱藏檔 1、空檔 1、太大 1
[[地端 AI 文件] [搜尋 切成 小塊] [測試]]
錯誤： chunk 大小必須大於 0，收到 0
```

寫完在 `go-basics` 底下依序跑：

```powershell
go run ./exercise04
go vet ./...
gofmt -l .
```

## 自我檢查

1. 為什麼 Go 把 error 放在最後一個回傳值，而不是第一個？
2. `%w` 和 `%v` 差在哪？什麼情況下 `errors.Is` 會認不出被包過的錯誤？
3. `pickExtractor` 為什麼先檢查大小、再檢查副檔名？順序交換會有什麼差別？
4. `defer` 適合用在哪三種收尾動作？為什麼要緊跟在取得資源之後寫？
5. 什麼時候可以用 `_` 丟掉回傳值，什麼時候絕對不行？

## 一句話總結

成功回傳結果加 `nil`，失敗回傳零值加 error；呼叫完立刻檢查；往上傳用 `%w` 加前後文，判斷種類用 `errors.Is`。下一課：struct 與 pointer。
