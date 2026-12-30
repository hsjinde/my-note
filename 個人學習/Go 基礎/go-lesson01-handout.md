# Go 第 1 課講義：程式骨架、變數、零值、格式化輸出

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson01/main.go` 與 `go-basics/exercise01/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson01`

## 這一課要學會什麼

1. 看懂一支 Go 程式的最小骨架：`package`、`import`、`func main()`。
2. 三種變數宣告方式：`var` 完整寫法、`:=` 短宣告、只宣告拿零值。
3. 理解「零值」：Go 的變數永遠有值，不存在未初始化。
4. 用 `const` 定義常數，用 `fmt.Printf` 做格式化輸出。
5. 知道 Go 不會自動轉換數字型別，整數和小數要自己轉。

這些是後面每一課的基礎。在 nas-doc-search 裡，檔案大小上限、模型名稱會寫成常數，檔案數和大小會用 `Printf` 印出來。

## 1. 程式骨架

```go
package main

import "fmt"

func main() {
	// 程式從這裡開始
}
```

- 每個 `.go` 檔都要先宣告自己屬於哪個 package，前面只能有註解和空行。`package main` 很特別，代表「這是一支可以直接執行的程式」；其他名稱的 package 是給別人 import 的，不能直接執行（第 7 課）。
- `import` 引入標準庫。**import 了卻沒用到，會編譯失敗**，Go 不允許留著沒用的東西。
- `func main()` 是程式進入點，相當於 Python 的 `if __name__ == "__main__":`。
- 程式碼區塊用大括號 `{ }` 包起來，不像 Python 靠縮排。縮排和空格交給 `gofmt` 統一處理。

一個資料夾就是一個 package，所以同一個資料夾裡只能有一個 `func main()`。這也是 `lesson01`、`exercise01` 要分開放的原因。

## 2. 三種變數宣告

```go
// 方式一：var 名稱 型別 = 值（完整寫法）
var projectName string = "nas-doc-search"

// 方式二：:= 短宣告，Go 自動推斷型別（最常用，但只能在函式內使用）
// Python 對照：file_count = 42
fileCount := 42
sizeMB := 3.5 // 推斷為 float64

// 方式三：只宣告不給值 → 自動得到「零值」
var status string // 零值是 ""
var retries int   // 零值是 0
var done bool     // 零值是 false
```

| 寫法 | 用時機 |
|---|---|
| `x := 值` | 函式內、型別可由右邊推斷時，最常用 |
| `var x 型別 = 值` | 需要明確指定型別，或在函式外宣告 |
| `var x 型別` | 先宣告、之後再賦值，初始是零值 |

Go 的命名慣例是駝峰式：Python 的 `file_count` 在 Go 寫成 `fileCount`。

### `:=` 是宣告，`=` 是改值

Python 兩件事都用 `=`，Go 分得很清楚：

```go
count := 1 // 宣告新變數
count = 2  // 改掉已經存在的變數
// count := 3 // 編譯錯誤：no new variables on left side of :=
```

同一個作用範圍裡，同一個名稱只能宣告一次，之後要改值就用 `=`。

型別也在宣告時就固定了。`count` 是 `int`，之後不能像 Python 那樣改放字串。

## 3. 零值：Go 沒有「未初始化」

Python 要先寫 `x = None` 佔位，Go 不用。只宣告、不給值的變數，會自動拿到該型別的零值：

| 型別 | 零值 |
|---|---|
| `int` 等數字 | `0` |
| `float64` | `0` |
| `string` | `""`（空字串） |
| `bool` | `false` |
| slice / map / pointer | `nil`（第 3、5 課會用到） |

這個設計讓你不用擔心「變數還沒給值就拿來用」。後面 map 計數可以直接 `counts[ext]++`，就是靠 int 零值是 0（第 3 課）。

`nil` 有點像 Python 的 `None`，但只有特定型別能用。`string` 和 `int` 不能是 `nil`，它們的零值就是 `""` 和 `0`。

## 4. 常數 const

```go
const defaultModel = "qwen3.5:4b"
```

編譯時就決定，之後不能改。適合放上限、預設值這類「寫死但要有名字」的數字和字串，之後第 2 課的 `maxSize`、第 4 課的 10 MB 上限都是這個用法。

`const` 只能搭配 `=`，寫成 `const x := 1` 會編譯失敗。

## 5. 數字型別不會自動轉換

`fileCount := 42` 推斷為 `int`，`sizeMB := 3.5` 推斷為 `float64`。Python 可以直接寫 `1 * 2.5`，但 Go 的 `int` 變數和 `float64` 變數不能直接一起運算，會編譯失敗（mismatched types），要自己寫清楚怎麼轉：

```go
sizeBytes := 2048000
const bytesPerMB = 1024 * 1024

fmt.Println(sizeBytes / bytesPerMB)          // 1，整數相除會捨去小數，像 Python 的 //
fmt.Println(float64(sizeBytes) / bytesPerMB) // 1.953125，先轉成小數再除
```

第二行只有 `sizeBytes` 需要轉。`bytesPerMB` 是沒有寫型別的常數，Go 會依照運算的另一邊決定它的型別，所以寫 `float64(bytesPerMB)` 是多餘的。**變數要轉，沒寫型別的常數不用轉。**

## 6. 輸出：Println 與 Printf

`fmt.Println` 類似 Python 的 `print()`，參數之間自動加空格、結尾自動換行：

```go
fmt.Println("專案：", projectName) // 專案： nas-doc-search
```

`fmt.Printf` 類似 Python 的 f-string，差別是先用格式動詞（`%d` 這類記號）佔位，值再依序寫在後面。它**不會自動換行**，要自己加 `\n`：

```go
fmt.Printf("檔案數：%d，大小：%.1f MB\n", fileCount, sizeMB)
fmt.Printf("零值 → status=%q retries=%d done=%v\n", status, retries, done)
fmt.Printf("sizeMB 的型別是 %T\n", sizeMB)
```

輸出：

```text
檔案數：42，大小：3.5 MB
零值 → status="" retries=0 done=false
sizeMB 的型別是 float64
```

常用格式動詞：

| 動詞 | 用途 | 範例 |
|---|---|---|
| `%d` | 整數 | `42` |
| `%.1f` / `%.2f` | 小數，指定小數位數 | `3.5` / `1.95` |
| `%s` | 字串 | `報告.pdf` |
| `%q` | 加引號的字串（看得出空字串） | `""` |
| `%v` | 任何值（萬用） | `false`、`[a.pdf b.txt]` |
| `%T` | 型別 | `float64` |

除錯時 `%q` 很好用。空字串用 `%s` 印出來什麼都看不到，用 `%q` 會印出 `""`，和「只有空格的字串」一眼分得出來。

動詞和型別要對得上。用 `%d` 印小數 `3.5` 可以編譯，但畫面會出現 `%!d(float64=3.5)`。看到輸出裡有 `%!`，就是動詞和後面的值對不上（型別或數量），`go vet` 也會幫你抓出來。

## 7. 三個常用指令

在 `go-basics` 目錄下執行：

| 指令 | 做什麼 |
|---|---|
| `go run ./lesson01` | 編譯並執行這個資料夾的程式 |
| `go vet ./...` | 檢查能編譯但可能有問題的寫法；`./...` 代表底下所有資料夾 |
| `gofmt -l .` | 列出格式不合規的檔案，沒有輸出就是全部通過 |

要讓 Go 直接幫你排好格式，用 `go fmt ./...`。

## 常見坑

1. **import 了沒用到**：編譯直接失敗。刪掉沒用的 import，或先把功能寫完。
2. **函式裡宣告了變數沒用到**：一樣編譯失敗。不需要的值可以用 `_` 接（第 3 課）。
3. **`:=` 用在函式外**：短宣告只能在函式內，函式外要用 `var`。
4. **`Printf` 忘了 `\n`**：輸出會全部黏在同一行。
5. **整數除法**：`2048000 / 1048576` 兩個整數相除，結果還是整數（這裡是 `1`）。要小數結果，先用 `float64(...)` 轉換。
6. **轉型轉錯位置**：`float64(sizeBytes / bytesPerMB)` 是先整數相除、捨去小數後才轉，結果是 `1`。要轉的是相除之前的 `sizeBytes`。
7. **同一個名稱重複 `:=`**：第二次開始用 `=`。

## 練習 exercise01 回顧（已完成）

練習把這一課的東西串起來：宣告檔名和位元組數、印出 `pageCount` 的零值、用 `const bytesPerMB = 1024 * 1024` 定義換算常數、把位元組轉成 MB 印出兩位小數。

檢查點：

- `var pageCount int` 印出來是 `0`，這就是零值，不需要先賦值。
- `sizeMB := float64(sizeBytes) / bytesPerMB`：先轉 `float64` 再除，結果才是小數；`2048000` bytes 約等於 `1.95` MB。
- `%.2f` 控制小數兩位，`%s` 印檔名。

```powershell
go run ./exercise01
go vet ./...
gofmt -l .
```

## 自我檢查

1. `package main` 和其他 package 有什麼不同？
2. `:=` 和 `var` 各適合用在什麼場合？`:=` 有什麼限制？
3. `string`、`int`、`bool` 的零值分別是什麼？為什麼 Go 要設計零值？
4. `%q` 和 `%s` 印同一個空字串，畫面上有什麼差別？
5. 為什麼 `float64(sizeBytes) / bytesPerMB` 要先轉型別？不轉會發生什麼事？

## 一句話總結

Go 程式從 `package main` 加 `func main()` 開始；變數用 `:=` 宣告、永遠有零值；輸出用 `Printf` 加格式動詞。下一課：if、for、switch 流程控制。
