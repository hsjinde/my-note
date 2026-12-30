# Go 第 6 課講義：interface

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson06/main.go` 與 `go-basics/exercise06/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson06`

## 這一課要學會什麼

1. 定義 interface，並讓不同的型別符合它。
2. 用 interface 當參數、用 map 做註冊表，加新格式時不用改主流程。
3. 認識標準庫的兩個小 interface：`fmt.Stringer` 和 `error`。
4. 用 `errors.As` 取出自訂錯誤的欄位。
5. 用 type assertion 和 type switch 判斷 interface 裡裝的是什麼。

在 nas-doc-search 裡會設計一個 `Extractor` 介面，PDF、Word、純文字各寫一個實作。主流程只認 `Extractor`，之後要支援 `.pptx`，加一個實作和一行註冊就好。

## 為什麼這樣設計

Python 是 duck typing：物件有 `extract()` 就能呼叫，但要跑到那一行才知道有沒有。

Go 的 interface 保留這個彈性，把檢查提前到編譯時。interface 只列出「需要哪些 method」，任何型別只要有這些 method 就**自動符合**，不用寫 `implements`。Python 的 `typing.Protocol` 最接近這個概念。

慣例是 interface 要小，1～3 個 method 就好，由「使用的一方」定義自己需要什麼。

## 1. 定義 interface

```go
// Python：
//
//	class Extractor(Protocol):
//	    def extract(self, path: str) -> str: ...
//	    def name(self) -> str: ...
type Extractor interface {
	Extract(path string) (string, error)
	Name() string
}
```

裡面只有 method 的簽名，沒有欄位，也沒有內容。它描述的是「能做什麼」，不管「怎麼做」。

## 2. 實作 interface

```go
type PDFExtractor struct{} // 沒有欄位的 struct，只用來掛 method

func (PDFExtractor) Extract(path string) (string, error) {
	return "（假裝從 PDF 抽出的文字）" + path, nil
}
func (PDFExtractor) Name() string { return "pdf" }
```

`PDFExtractor` 有 `Extract` 和 `Name`，簽名也一樣，就符合 `Extractor`。method 裡用不到 receiver 時，名字可以省略，只寫 `(PDFExtractor)`。

實作可以有自己的欄位，`TextExtractor` 就多了 `MaxBytes` 設定。`Extractor` 看不到這個欄位，也不需要知道。

### 編譯期檢查

```go
var _ Extractor = PDFExtractor{}
```

意思是「把 `PDFExtractor{}` 放進 `Extractor` 變數，然後丟掉」。它不做任何事，但如果少寫一個 method，這一行就會編譯失敗，並告訴你缺什麼：

```text
PDFExtractor does not implement Extractor (missing method Extract)
```

### pointer receiver 會影響誰符合 interface

如果 method 用 pointer receiver 宣告，只有 pointer 符合 interface，值不符合：

```go
func (e *ExtractError) Error() string { return e.Path + "：" + e.Reason }

var err error = &ExtractError{Path: "a.xyz"} // 可以
// var err error = ExtractError{Path: "a.xyz"} // 編譯錯誤：method Error has pointer receiver
```

看到 `has pointer receiver` 這種訊息，多半是少了 `&`。

## 3. 用 interface 當參數

```go
func run(e Extractor, path string) {
	text, err := e.Extract(path)
	if err != nil {
		fmt.Printf("  [%s] 失敗：%v\n", e.Name(), err)
		return
	}
	fmt.Printf("  [%s] %s\n", e.Name(), text)
}

run(PDFExtractor{}, "a.pdf")
run(TextExtractor{MaxBytes: 1024}, "b.txt")
run(TextExtractor{}, "c.txt") // MaxBytes 是零值 0，所以失敗
```

`run` 不知道也不在乎拿到哪一種實作。寫測試時可以傳一個假的 `Extractor` 進去，不用準備真的 PDF。

## 4. 用 map 做註冊表

```go
var registry = map[string]Extractor{
	".pdf": PDFExtractor{},
	".txt": TextExtractor{MaxBytes: 1 << 20}, // 1 << 20 是 2 的 20 次方，也就是 1 MB
	".md":  TextExtractor{MaxBytes: 1 << 20},
}
```

value 的型別是 `Extractor`，所以可以放不同的實作。查詢用第 3 課的 comma-ok：

```go
e, ok := registry[ext]
if !ok {
	return "", &ExtractError{Path: path, Reason: "沒有對應的 Extractor"}
}
return e.Extract(path)
```

第 2 課用 `switch` 依副檔名分派，每加一種格式就要改那段 `switch`。改成註冊表之後，主流程固定不動，只要在 map 多加一行。

## 5. fmt.Stringer：自訂印出來的樣子

```go
type Chunk struct {
	Index int
	Text  string
}

// Python：def __str__(self) -> str:
func (c Chunk) String() string {
	return fmt.Sprintf("Chunk#%d(%d 字)", c.Index, len([]rune(c.Text)))
}

fmt.Println(Chunk{Index: 3, Text: "地端文件搜尋"}) // Chunk#3(6 字)
```

標準庫的 `fmt.Stringer` 只要求一個 method：`String() string`。只要有它，`fmt.Println` 和 `%v`、`%s` 就會自動使用。

### 算字數要用 []rune

`len("地端")` 是 6，不是 2。Go 的 `len(字串)` 算的是 **byte 數**，中文字在 UTF-8 裡通常佔 3 個 bytes。`rune` 代表一個 Unicode 字元，先轉成 `[]rune` 再取長度，才會得到 2，和 Python 的 `len()` 一樣。

用索引取字串也有同樣的問題，`"地端"[0]` 拿到的是第一個 byte，不是「地」。

## 6. 自訂 error 型別

`error` 本身就是一個 interface：

```go
type error interface {
	Error() string
}
```

所以任何有 `Error() string` 的型別都能當錯誤用。需要讓錯誤帶資料時，就自己定義 struct：

```go
type ExtractError struct {
	Path   string
	Reason string
}

func (e *ExtractError) Error() string {
	return e.Path + "：" + e.Reason
}
```

呼叫端用 `errors.As` 把它取出來，讀裡面的欄位：

```go
// Python：except ExtractError as e: print(e.path)
var ee *ExtractError
if errors.As(err, &ee) {
	fmt.Println("找不到解析器，路徑 =", ee.Path)
}
```

先宣告一個空變數，再把它的位址 `&ee` 傳進去。找到的話，`errors.As` 會把錯誤放進 `ee` 並回傳 `true`。就算錯誤被 `%w` 包過，也找得到。

| | 問的問題 | 適合 |
|---|---|---|
| `errors.Is(err, ErrEmpty)` | 是不是「這一個」錯誤？ | sentinel error（第 4 課） |
| `errors.As(err, &ee)` | 是不是「這一種型別」？是的話給我 | 帶欄位的自訂錯誤 |

## 7. type assertion 與 type switch

interface 變數只能呼叫 interface 列出的 method。想用原本型別的欄位，要先取出來：

```go
var e Extractor = TextExtractor{MaxBytes: 2048}
if t, ok := e.(TextExtractor); ok {
	fmt.Println(t.MaxBytes) // 2048
}
```

`e.(TextExtractor)` 叫 type assertion，意思是「我認為裡面裝的是 TextExtractor」。猜錯時，有接 `ok` 會得到 `false`，**沒接 `ok` 就會 panic**。

有好幾種可能時用 type switch：

```go
values := []any{42, "hello", 3.14, nil}
for _, v := range values {
	switch x := v.(type) {
	case int:
		fmt.Println("int，加一 =", x+1) // 這裡的 x 是 int
	case string:
		fmt.Println("string，長度 =", len(x)) // 這裡的 x 是 string
	case nil:
		fmt.Println("nil")
	default:
		fmt.Printf("其他型別 %T\n", x)
	}
}
```

對應 Python 的 `isinstance` 判斷。`case` 也可以放 interface，例如 `case fmt.Stringer:` 會接住所有有 `String()` 的型別。

`any` 是 `interface{}` 的別名，沒有要求任何 method，所以什麼都能裝。代價是編譯器幫不上忙，取用前都要判斷型別。能寫明確型別就不要用 `any`。

## 常見坑

1. **method 簽名差一點就不符合**：名稱、參數、回傳值都要一樣。加上 `var _ Extractor = ...`，錯了會馬上知道。
2. **pointer receiver 卻傳值**：編譯失敗，補上 `&`。
3. **type assertion 沒接 `ok`**：型別不對就 panic。
4. **對 nil interface 呼叫 method**：`var e Extractor` 還沒放東西就呼叫 `e.Name()`，會 panic。
5. **用 `len` 算中文字數**：算到的是 bytes，要用 `len([]rune(s))`。
6. **用自訂型別的變數回傳 nil 錯誤**：

```go
func bad() error {
	var e *ExtractError // nil pointer
	return e            // 回傳後 err != nil 會是 true！
}
```

interface 會記住「型別」和「值」兩件事。這裡值是 nil，但型別是 `*ExtractError`，所以整個 interface 不等於 `nil`。沒有錯誤時，直接寫 `return nil`。

7. **太早設計 interface**：只有一種實作、也沒有測試需要時，先用普通型別就好。

## 練習 exercise06（只給思路，不給解答）

設計 `Extractor`，用註冊表分派。這題和範例的差別是 `Extract` 收的是檔案內容，不是路徑。

1. **先寫 interface 和兩個實作**，各加一行編譯期檢查，確定能編譯再往下寫。
2. **`MarkdownExtractor`**：用 `strings.Split` 切成行，每行照題目的順序處理。注意「去掉 `#`」用的 `strings.TrimLeft(line, "# ")` 是去掉開頭所有屬於 `#` 或空白的字元，`strings.TrimPrefix` 則是去掉一段完整的開頭文字。
3. **`UnsupportedError`**：receiver 用 pointer，回傳時就要寫 `&UnsupportedError{...}`。
4. **`extract`**：查不到和抽取失敗是兩種錯誤，前者回傳自訂型別，後者用 `%w` 包起來，前面加上 `Name()` 和路徑。
5. **`main`**：map 的 `range` 順序不固定，先收集 key 再排序（第 3 課）。先用 `errors.As` 判斷不支援的格式，剩下的才是其他錯誤。
6. **`Summary`**：注意 `String()` 用 value 還是 pointer receiver，會影響 `fmt.Println(summary)` 有沒有用到它。

預期輸出：

```text
略過 data/表格.xlsx（.xlsx）
略過 img/logo.png（.png）
notes/待辦.md → "待辦 寫 Go 做專案"
失敗： [markdown] notes/空白.md：沒有內容
readme.TXT → "地端 AI 文件搜尋"
成功 2、失敗 3
```

檢查點：失敗是 3 個，代表「略過」的兩個也算在失敗裡。

```powershell
go run ./exercise06
go vet ./...
gofmt -l .
```

## 自我檢查

1. 型別要怎麼「宣告」自己符合某個 interface？
2. `var _ Extractor = PDFExtractor{}` 這行的用途是什麼？
3. 用註冊表取代 `switch`，加新格式時差在哪裡？
4. `errors.Is` 和 `errors.As` 各適合什麼情況？
5. `e.(TextExtractor)` 有接 `ok` 和沒接，型別不對時各會怎樣？
6. 為什麼 `len("地端")` 不是 2？

## 一句話總結

interface 只描述「能做什麼」，有對應 method 的型別就自動符合；主流程只認 interface，換實作不用改流程。下一課：package 與專案結構。
