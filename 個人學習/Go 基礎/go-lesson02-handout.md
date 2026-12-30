# Go 第 2 課講義：if、for、switch 流程控制

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson02/main.go` 與 `go-basics/exercise02/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson02`

## 這一課要學會什麼

1. `if / else if / else` 的寫法，以及 if 的初始化敘述與變數作用範圍。
2. `for` 的四種形式——Go 只有 `for`，沒有 `while`。
3. `switch` 的兩種用法：比對值、無條件（取代一長串 if-else if）。
4. 分清楚 `return`、`break`、`continue` 各自離開哪裡。

在 nas-doc-search 裡，依副檔名選解析器用 `switch`，切 chunk 和失敗重試用 `for`，過濾太大或空的檔案用 `if`。

這一課開始會用到多個標準庫，`import` 用小括號包起來，一行一個：

```go
import (
	"fmt"
	"path/filepath"
	"strings"
)
```

使用時寫路徑的最後一段，所以 `path/filepath` 在程式裡是 `filepath.Ext(...)`。

## 1. if：條件不用括號，大括號一定要有

```go
sizeBytes := 60 * 1024 * 1024
const maxSize = 50 * 1024 * 1024

if sizeBytes > maxSize {
	fmt.Println("檔案太大，略過")
} else if sizeBytes == 0 {
	fmt.Println("空檔案，略過")
} else {
	fmt.Println("大小 OK，準備處理")
}
```

和 Python 的差別：`elif` 寫成 `else if`，區塊用大括號包起來，哪怕只有一行也**不能省略大括號**。條件外面不用加括號，這點和 Python 一樣。

`else` 必須和前面的 `}` 在同一行。Go 會在行尾自動補分號，`}` 後面換行就代表 if 已經結束，下一行的 `else` 會變成語法錯誤。這種錯 `gofmt` 修不了，要自己改。

### 條件一定要是 bool

Python 可以寫 `if count:`，把 0 當成 False。Go 不行，要寫出完整的比較：

```go
if count != 0 { // 不能寫 if count {
	fmt.Println("有檔案")
}
```

組合條件用符號，不是英文單字：

| Python | Go | 意思 |
|---|---|---|
| `and` | `&&` | 兩個都成立 |
| `or` | `\|\|` | 任一個成立 |
| `not` | `!` | 反過來 |

```go
if sizeBytes == 0 || sizeBytes > maxSize {
	fmt.Println("大小不合格")
}
```

### 用 return 提前結束

if 執行完之後，程式會**繼續往下跑**。上面的例子就算印了「檔案太大，略過」，後面的程式碼還是會執行。真的要停下來，得自己寫 `return`：

```go
if sizeBytes > maxSize {
	fmt.Println("檔案太大，略過")
	return // 離開目前的函式；在 main 裡就是整支程式結束
}
fmt.Println("走到這裡，代表大小沒問題")
```

這種「不合格就先離開」的寫法叫 guard clause。後面的程式碼不用再包一層 else，讀起來比較平。

## 2. if 的初始化敘述：變數只活在 if/else 裡

```go
fileName := "會議紀錄.DOCX"
if ext := strings.ToLower(filepath.Ext(fileName)); ext == ".docx" {
	fmt.Println("Word 檔，副檔名：", ext)
} else {
	fmt.Println("不是 Word 檔，副檔名：", ext)
}
// fmt.Println(ext) // ← 編譯錯誤：undefined: ext
```

分號前面先宣告並賦值，分號後面才是條件。`ext` 這種只在判斷時需要的暫時變數，離開 if/else 就消失，不會佔用外面的名稱。第 4 課的 `if err := processFile(...); err != nil` 就是同一個寫法。

作用範圍的規則是：**變數只活在宣告它的那對大括號裡**；寫在 `if` 或 `for` 開頭的變數，則活到整個 if/else 或迴圈結束。Python 的 if 區塊沒有這個限制，所以這裡很容易踩到另一個坑：

```go
status := "等待中"
if true {
	status := "處理中"     // := 在內層另外建了一個新變數
	fmt.Println(status) // 處理中
}
fmt.Println(status) // 等待中，外面的沒有變
```

要改外層的變數，內層就用 `=`。

順帶兩個標準庫函式，之後一直用到：

- `filepath.Ext(path)`：取出副檔名，包含點，例如 `.DOCX`。沒有副檔名（`README`）回傳空字串，有多個點時只取最後一段（`a.tar.gz` → `.gz`）。
- `strings.ToLower(s)`：轉小寫。比對副檔名前先轉小寫，`.PDF` 和 `.pdf` 才會被當成同一種。

## 3. for 的四種形式

Go 沒有 `while`，所有迴圈都是 `for`，差別只在寫法：

```go
// 3-1 經典三段式：初始化; 條件; 每圈結束做的事
for i := 0; i < 3; i++ {
	fmt.Println("三段式 i =", i)
}

// 3-2 只有條件（等於 Python 的 while）
retry := 0
for retry < 2 {
	retry++
	fmt.Println("while 式 retry =", retry)
}

// 3-3 無窮迴圈 + break / continue
n := 0
for {
	n++
	if n == 2 {
		continue // 跳過這一圈
	}
	if n > 4 {
		break // 跳出迴圈
	}
	fmt.Println("無窮迴圈 n =", n)
}

// 3-4 range 整數（Go 1.22+），等於 Python 的 for i in range(3)
for i := range 3 {
	fmt.Println("range 整數 i =", i)
}
```

| 形式 | 用時機 |
|---|---|
| 三段式 | 次數或起訖明確（第 3 課切 chunk 就是這個） |
| 只有條件 | 不知道跑幾次、看狀態決定（重試迴圈） |
| 無窮 + break | 先做再判斷，或跳出條件在中間 |
| range 整數 | 單純跑 N 次 |

幾個細節：

- 三段式的執行順序是：初始化（只做一次）→ 檢查條件 → 跑迴圈內容 → `i++` → 再檢查條件。
- `i++` 等於 Python 的 `i += 1`。它在 Go 是獨立的一行敘述，不能寫成 `j := i++`，也沒有 `++i`。
- `continue` 跳過這一圈剩下的內容，直接進下一圈；`break` 離開整個迴圈。所以 3-3 會印出 1、3、4。
- `range 3` 產生 0、1、2，不包含 3。不需要 `i` 時可以寫成 `for range 3 {`。

`range` 也能走訪清單，下一課會教。

## 4. switch：不需要 break、可以多值 case

```go
name := "筆記.md"
switch strings.ToLower(filepath.Ext(name)) {
case ".pdf":
	fmt.Println(name, "→ PDF 解析器")
case ".txt", ".md": // 多值 case：任一個符合就進來
	fmt.Println(name, "→ 純文字解析器")
default:
	fmt.Println(name, "→ 不支援，略過")
}
```

這很像 Python 的 `match`：由上往下比對，**執行完符合的 case 就自動跳出，不用寫 `break`**（C 和 Java 要寫）。多個值用逗號並列，任一符合就執行。都不符合時走 `default`；沒寫 `default` 就什麼都不做。

### for 裡面包 switch 時，break 只離開 switch

```go
for i := range 3 {
	switch i {
	case 1:
		break // 只離開 switch，迴圈會繼續
	}
	fmt.Println("i =", i) // 0、1、2 都會印
}
```

想在符合條件時離開迴圈，改用 `if` 判斷再 `break`。`continue` 和 `return` 不受影響，`continue` 一樣是進入下一圈，`return` 一樣是離開整個函式。

## 5. 無條件 switch：取代一長串 if-else if

switch 後面不寫值，每個 case 放一個布林條件，由上往下第一個成立的執行：

```go
score := 0.83
switch {
case score >= 0.8:
	fmt.Println("高度相關")
case score >= 0.5:
	fmt.Println("可能相關")
default:
	fmt.Println("不相關")
}
```

注意順序：`0.83` 同時符合前兩個條件，但只會進第一個。範圍判斷要把嚴格的條件排前面。第 4 課用 `errors.Is` 分類錯誤，用的也是這個形式。

## 常見坑

1. **條件加括號**：`if (x > 0) {` 可以編譯，但不合 Go 慣例，`gofmt` 會自動拿掉括號。
2. **`else` 換行寫**：`}` 和 `else` 必須同一行，否則編譯失敗。
3. **if 初始化的變數拿出來用**：作用範圍只到 if/else 結束，外面用會 `undefined`。
4. **副檔名忘了轉小寫**：`.PDF` 比對不到 `.pdf`，檔案被誤判不支援。
5. **switch case 順序**：無條件 switch 只進第一個成立的 case，範圍條件要由嚴到寬排。
6. **無窮迴圈忘了 break 條件**：`for {}` 裡一定要有能跳出的路徑，不然程式會停不下來。卡住時按 `Ctrl+C` 中斷。
7. **寫成 `or`、`and`**：Go 用 `||`、`&&`。
8. **判斷完忘了 `return`**：印了「略過」卻繼續往下處理。
9. **內層誤用 `:=`**：建了新變數，外層的值沒有改到。
10. **複製範例忘了對齊變數**：貼過來的程式碼用的是範例的 `name`，你的變數叫 `fileName`，結果判斷的是另一個檔案。

## 練習 exercise02 回顧（已完成）

練習模擬處理一個檔案的完整流程，三段正好對應這一課的三個主題：

1. **大小判斷（if + 提前 return）**：超過 50 MB 上限或大小為 0，印原因後直接 `return` 結束 `main`，也就是第 1 節的 guard clause，之後處理檔案時會一直用。
2. **副檔名分派（switch）**：先 `strings.ToLower(filepath.Ext(...))` 轉小寫再 switch，`.txt` 和 `.md` 用多值 case 合併，不支援的格式印訊息後 `return`，不會繼續往下跑重試。
3. **失敗重試（while 式 for）**：`const maxRetries = 3`、`succeedOn` 模擬第幾次成功。把 `succeedOn` 改成 2 會在第二次成功跳出；改成 5 則三次都失敗、印「放棄」。兩種結果都要驗證過，才算迴圈寫對。

檢查點：

- 重試迴圈裡 `retry` 先 `++` 再判斷，所以第一次印的是「第 1 次嘗試」，不是第 0 次。
- 目前程式裡的 `fileName` 是 `test.exe`，會在 `switch` 的 `default` 就 `return`，跑不到重試。要驗證重試，先改成支援的格式，例如 `test.pdf`。

```powershell
go run ./exercise02
go vet ./...
gofmt -l .
```

## 自我檢查

1. Go 的 if 和 Python 的 if，寫法上有哪兩個明顯差別？
2. `if ext := ...; ext == ".docx"` 裡的 `ext`，在 if/else 之外能用嗎？為什麼要這樣寫？
3. 想寫 Python 的 `while retry < 3:`，Go 怎麼寫？
4. switch 的 case 為什麼不用寫 `break`？多值 case 怎麼寫？
5. 無條件 switch 的 case 順序為什麼重要？舉一個排反了會出錯的例子。

## 一句話總結

Go 只有 `for` 一種迴圈、四種寫法；if 可以帶初始化敘述縮小變數範圍；switch 不用 break、多值 case、無條件形式取代 if-else if 長串。下一課：slice 與 map。
