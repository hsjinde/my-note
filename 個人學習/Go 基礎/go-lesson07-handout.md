# Go 第 7 課講義：package、大小寫匯出、專案結構

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson07/`（`main.go`、`internal/store/store.go`、`internal/textutil/textutil.go`）與 `go-basics/exercise07/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson07`

## 這一課要學會什麼

1. 把程式拆成多個 package，並知道 import 路徑怎麼組成。
2. 用第一個字母的大小寫控制外面能不能使用。
3. 知道 `internal/` 資料夾的保護作用。
4. 寫 package 說明，並用 `go doc` 查看。

nas-doc-search 會拆成這樣，這一課的 `lesson07` 就是縮小版：

```text
cmd/server/main.go     程式進入點，只負責組裝
internal/store/        SQLite 存取
internal/watcher/      fsnotify 監控
internal/extractor/    各種格式的解析器
```

## 為什麼這樣設計

Python 用底線開頭表示「私有」，只是約定，外面還是讀得到。Go 用**第一個字母的大小寫**決定，並且由編譯器強制執行。

| | Python | Go |
|---|---|---|
| 一個模組 | 一個 `.py` 檔 | 一個**資料夾**，裡面可以有多個 `.go` 檔 |
| 私有 | `_name`（約定） | `name` 小寫開頭（編譯器強制） |
| 公開 | `name` | `Name` 大寫開頭 |
| 匯入單一函式 | `from store import new` | 沒有這種寫法，一律 `store.New()` |

這樣做的好處是：小寫的東西可以放心改，因為外面不可能有人在用。

## 1. module、package、資料夾的關係

```text
go-basics\
  go.mod                              module gobasics
  lesson07\
    main.go                           package main
    internal\store\store.go           package store
    internal\textutil\textutil.go     package textutil
```

- **module** 是整個專案，名稱寫在 `go.mod` 第一行，這裡是 `gobasics`。
- **package** 是一個資料夾。同一個資料夾的 `.go` 檔都要寫同一個 package 名稱（測試檔有例外，先不管）。
- 同一個 package 的檔案可以直接互相使用，不用 import，小寫的也看得到。
- package 名稱慣例和資料夾同名，全小寫、一個單字、不加底線。

## 2. import 自己的 package

import 路徑 = **module 名稱 + 資料夾路徑**，一律用 `/`：

```go
import (
	"errors"
	"fmt"

	"gobasics/lesson07/internal/store"
	"gobasics/lesson07/internal/textutil"
)
```

標準庫放上面，空一行，再放自己的 package，這是慣例。不能用 Python 的 `from . import store` 這種相對寫法。

使用時寫 `package名稱.匯出名稱`：

```go
s := store.New()
s.Add("notes/待辦.md", 120)
fmt.Println(textutil.DefaultChunkSize)
```

因為前面一定會有 package 名稱，取名時就不用重複。寫 `store.New()` 就夠清楚，不必叫 `store.NewStore()`。

## 3. 大小寫決定匯出

```go
type File struct {
	Path string // 大寫：外面可以讀寫
	Size int64
	hash string // 小寫：只有 store 這個 package 看得到
}

func New() *Store                  // 匯出
func normalize(path string) string // 不匯出，內部工具
```

規則適用所有名稱：型別、函式、method、欄位、常數、變數。

在 `main.go` 寫 `f.hash` 會編譯失敗：

```text
f.hash undefined (type store.File has no field or method hash, but does have method Hash)
```

編譯器對外面的程式就當作沒有 `hash` 這個欄位，並順便提示有一個名稱很像的 `Hash` 可以用。

### 用 method 控制怎麼存取

`Store` 的型別是大寫，欄位全部小寫：

```go
type Store struct {
	files map[string]File
}

func (f File) Hash() string { return f.hash } // 外面只能讀，不能改
```

外面不能直接動 `files`，只能透過 `Add`、`Get`、`List`。這樣 `Store` 就能保證 key 一定先經過 `normalize`，查詢時大小寫和斜線方向不同也找得到。以後把 map 換成 SQLite，外面的程式也不用改。

讀取欄位的 method 慣例直接叫 `Hash()`，不叫 `GetHash()`。

### 匯出錯誤

`store.ErrNotFound` 是大寫開頭，別的 package 才能拿來判斷：

```go
if _, err := s.Get("nope.pdf"); errors.Is(err, store.ErrNotFound) {
	fmt.Println("找不到")
}
```

`Get` 找不到時回傳 `File{}, ErrNotFound`。`File{}` 是所有欄位都是零值的 struct，就是第 4 課說的「失敗回傳零值 + 錯誤」。

## 4. internal：只給自己人用

放在 `internal/` 底下的 package，只有 `internal` 的上一層資料夾以內的程式能 import。

`lesson07/internal/store` 的上一層是 `lesson07`，所以 `lesson07/main.go` 可以用，`exercise07/main.go` 就不行：

```text
use of internal package gobasics/lesson07/internal/store not allowed
```

大小寫管的是「package 裡面的東西」，`internal` 管的是「整個 package 誰能用」。自己專案的程式碼預設放 `internal/`，之後要改就不用擔心影響別人。

## 5. 說明文件與 go doc

```go
// Package store 負責保存檔案清單。
package store

// New 建立一個空的 Store。
func New() *Store
```

註解緊貼在宣告上方，中間不能空行，開頭寫被說明的名稱。`go doc` 會把它們整理出來，相當於 Python 的 docstring 加上 `help()`：

```powershell
go doc ./lesson07/internal/store
```

`go doc` 只會列出匯出的名稱，所以也能用來檢查自己到底公開了哪些東西。

## 6. 範例裡的新寫法

- **反引號字串**：`` `docs\規格書.pdf` `` 裡的 `\` 不會被當成跳脫字元，像 Python 的 `r"..."`。
- **`strings.ReplaceAll(path, "\\", "/")`**：把所有 `\` 換成 `/`。一般雙引號字串裡，`\` 要寫成 `\\`。
- **`slices.SortFunc`**：struct 不能直接用 `slices.Sort`，要自己提供比較規則：

```go
slices.SortFunc(out, func(a, b File) int {
	return strings.Compare(a.Path, b.Path)
})
```

比較函式回傳負數代表 `a` 排前面，正數代表 `b` 排前面，0 代表相等。效果等於 Python 的 `sorted(out, key=lambda f: f.path)`。

## 常見坑

1. **函式寫好了，外面卻說 undefined**：先看第一個字母是不是小寫。
2. **import 路徑寫錯**：要從 `go.mod` 的 module 名稱開始，不是從硬碟路徑，也不是相對路徑。
3. **兩個 package 互相 import**：`a` 用 `b`、`b` 又用 `a`，會編譯失敗（import cycle not allowed）。把共用的部分抽到第三個 package，或搬到其中一邊。
4. **同一個資料夾放兩種 package 名稱**：編譯失敗。要拆就開新資料夾。
5. **什麼都放進 `utils`**：看名稱不知道裡面有什麼。依用途命名，例如 `store`、`filter`。
6. **什麼都匯出**：先用小寫，真的有別的 package 需要再改大寫。
7. **變數名稱蓋掉 package 名稱**：寫了 `store := store.New()` 之後，這個範圍裡就用不到 `store` package 了。範例用 `s` 就是這個原因。

## 練習 exercise07（只給思路，不給解答）

把第 3 課的「篩選檔案」拆成獨立的 package。這題要自己建資料夾和檔案。

1. **先建最小的 package**：建立 `exercise07\internal\filter\filter.go`，寫好 package 說明和一個簡單的 `IsSupported`，在 `main.go` import 進來呼叫，確定路徑沒錯再繼續。
2. **小工具先寫**：`ext` 和 `isHidden` 是另外三個函式的材料。檔名要用 `filepath.Base` 取出來才判斷，`docs/.~規格書.pdf` 的隱藏點在檔名，不在整串路徑的開頭。
3. **支援清單**：用小寫的 package 變數。可以選 slice 或 `map[string]bool`，想想哪一種查詢比較好寫。
4. **`Supported`**：直接呼叫 `IsSupported`，不要把判斷重寫一次。
5. **`CountByExt`**：回傳 map，由 `main` 負責排序後印出。想一下要傳入全部路徑，還是篩選過的路徑，才會符合預期輸出。
6. **第 3 小題**：在 `main.go` 呼叫 `filter.ext`，讀一次錯誤訊息再刪掉，之後遇到就認得。

預期輸出：

```text
支援的檔案： [docs/規格書.PDF notes/待辦.md docs/報價單.pdf notes/readme.txt]
.md：1 個
.pdf：2 個
.txt：1 個
logo.png 支援嗎？ false
```

```powershell
go run ./exercise07
go doc ./exercise07/internal/filter
go vet ./...
gofmt -l .
```

檢查點：`go doc` 的輸出應該只看得到三個匯出的函式，看不到 `ext` 和 `isHidden`。

## 自我檢查

1. module 和 package 有什麼不同？import 路徑怎麼組成？
2. `Path` 和 `hash` 這兩個欄位，別的 package 能不能用？由誰決定？
3. `Store` 的 `files` 為什麼要小寫？
4. `exercise07` 能不能 import `lesson07/internal/store`？為什麼？
5. 遇到 import cycle 可以怎麼處理？

## 一句話總結

一個資料夾是一個 package，大寫開頭才給外面用，`internal/` 只給自己專案用。下一課：檔案操作與資料夾掃描。
