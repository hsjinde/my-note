# Go 第 5 課講義：struct、method、pointer

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson05/main.go` 與 `go-basics/exercise05/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson05`

## 這一課要學會什麼

1. 用 `struct` 把相關的資料綁在一起，用 method 替它加上行為。
2. 分清楚「複製一份」和「改到本尊」，看懂 `*File`、`&f`。
3. 知道 method 什麼時候用 value receiver、什麼時候用 pointer receiver。
4. 用 `NewXxx` 寫建構函式，用組合重複使用欄位和 method。

在 nas-doc-search 裡，掃描結果會存成 `File{Path, Size, ModTime}`，再寫進 SQLite、轉成 JSON 回傳給 API。`Scanner` 這種有狀態、會被修改的物件則會用 pointer receiver。

## 為什麼這樣設計

Go 沒有 class，也沒有繼承。資料放在 struct，行為寫成 method，要重複使用就把一個 struct 放進另一個。

| | Python | Go |
|---|---|---|
| 定義資料 | `class` / `@dataclass` | `type File struct { ... }` |
| 方法 | 寫在 class 裡，第一個參數是 `self` | 寫在 struct 外面，用 receiver |
| `b = a` | 兩個名字指向同一個物件 | 複製一份 struct |
| 傳進函式後修改欄位 | 會改到原本的物件 | 預設改到複本，要傳 pointer 才會改到原本的 |
| 重複使用 | 繼承 | 組合 |

好處是看函式簽名就有線索：參數是 `File`，函式改不到你的欄位；參數是 `*File`，就要留意它可能會改。

## 1. 定義和建立 struct

```go
type File struct {
	Path    string
	Size    int64
	ModTime time.Time
}

f := File{Path: "docs/規格書.PDF", Size: 3_145_728}
fmt.Println(f.Path, f.Size, f.ModTime.IsZero()) // docs/規格書.PDF 3145728 true
fmt.Printf("%+v\n", f)                          // 連欄位名稱一起印，除錯很好用
```

- `type 名稱 struct` 定義一個新型別，概念接近 Python 的 `@dataclass`。
- 建立時寫欄位名稱，順序就不重要，以後加欄位也不會壞掉。
- 沒寫到的欄位是零值。`ModTime` 沒給，所以 `IsZero()` 是 `true`。
- 用 `.` 讀寫欄位：`f.Size = 100`。

拆成多行寫時，**每一行結尾都要有逗號，最後一行也要**，否則編譯失敗：

```go
f := File{
	Path: "a.pdf",
	Size: 100, // 這個逗號不能省
}
```

第 4 課的 `[]struct{ path string; size int64 }{...}` 是沒有名字的 struct，只在一個地方用到時很方便。會重複使用的就像這裡一樣取名字。

## 2. method 與 value receiver

```go
// Python：def ext(self) -> str:
func (f File) Ext() string {
	return strings.ToLower(filepath.Ext(f.Path))
}
```

`func` 和名稱中間的 `(f File)` 叫 receiver，作用等於 Python 的 `self`，只是名字自己取，慣例用型別的第一個小寫字母。呼叫方式是 `f.Ext()`。

這裡的 receiver 是 `File`，叫 **value receiver**。呼叫時 `f` 會被複製一份，適合只讀資料的 method。

## 3. pointer receiver：要修改自己時用

```go
func (f *File) Touch(t time.Time) {
	f.ModTime = t
}

f.Touch(time.Date(2026, 12, 10, 9, 0, 0, 0, time.Local)) // f 的 ModTime 真的被改了
```

`*File` 是「指向 File 的 pointer」。拿到的是原本那份資料的位置，所以改得到本尊。

如果寫成 `func (f File) Touch(...)`，程式一樣能編譯、能執行，但改的是複本，呼叫完原本的 `f` 沒有變。這種錯不會有任何錯誤訊息。

| 情況 | 用哪一種 |
|---|---|
| method 會修改欄位 | pointer receiver |
| struct 很大，不想每次複製 | pointer receiver |
| 小型、只讀的資料 | value receiver |
| 同一個型別已經有 method 用 pointer | 全部統一用 pointer |

範例的 `File` 故意混用兩種，只是為了對照。`Scanner` 才是平常的寫法，全部用 pointer。

### 順帶：Go 的時間格式

`f.ModTime.Format("2006-01-02 15:04")` 會印出 `2026-12-10 09:00`。Go 不用 `%Y-%m-%d`，而是拿 `2006-01-02 15:04:05` 這個固定的參考時間示範你要的樣子。數字不能改，寫成別的日期就會印出奇怪的結果。

## 4. 值和 pointer

先記兩個符號：

| 寫法 | 意思 |
|---|---|
| `&f` | 取得 `f` 的位址，得到 pointer |
| `*File`（寫在型別的位置） | 「指向 File 的 pointer」這個型別 |
| `*p`（寫在變數前面） | pointer 指到的那份資料 |

```go
g := f // 複製整份
g.Size = 0
fmt.Println(f.Size, g.Size) // 3145728 0，f 不受影響

func renameCopy(f File) { f.Path = "改掉了.pdf" }  // 改到複本
func renamePtr(f *File) { f.Path = "改掉了.pdf" } // 改到本尊

renameCopy(f) // f.Path 沒變
renamePtr(&f) // f.Path 變了

p := &f      // p 的型別是 *File
p.Size = 999 // f.Size 也變成 999
```

透過 pointer 存取欄位一樣用 `.`，`p.Size` 是 `(*p).Size` 的簡寫，Go 會自動處理。呼叫 method 也是：`f.Touch(t)` 會自動變成 `(&f).Touch(t)`。

函式的參數就沒有這種自動轉換，`renamePtr` 要的是 `*File`，必須自己寫 `&f`。

### 複製 struct 時，裡面的 slice 和 map 仍然共用

```go
type Doc struct {
	Path string
	Tags []string
}

a := Doc{Path: "a.pdf", Tags: []string{"規格"}}
b := a
b.Tags[0] = "改掉了"
fmt.Println(a.Tags) // [改掉了]，a 也被影響
```

複製 `Doc` 時，`Path` 是獨立的，但 `Tags` 兩邊指向同一塊記憶體，和第 3 課「切片共用記憶體」是同一回事。需要獨立副本就用 `slices.Clone`。

### nil pointer

pointer 的零值是 `nil`，像 Python 的 `None`。對 nil pointer 存取欄位會 panic：

```go
var nothing *File
fmt.Println(nothing == nil) // true
// fmt.Println(nothing.Path) // panic: invalid memory address or nil pointer dereference
```

看到 `nil pointer dereference`，就去找哪個 pointer 還沒指向任何東西。

## 5. 建構函式 NewXxx

Go 沒有 `__init__`，慣例是寫一個叫 `NewXxx` 的普通函式，回傳準備好的 pointer：

```go
type Scanner struct {
	Root  string
	Files []File
	seen  map[string]bool
}

func NewScanner(root string) *Scanner {
	return &Scanner{
		Root: root,
		seen: make(map[string]bool),
	}
}
```

`Scanner` 需要建構函式，因為 `seen` 的零值是 nil map，直接寫入會 panic（第 3 課）。`Files` 是 slice，nil 就能 append，不用特別準備。

回傳函式裡建立的 `&Scanner{...}` 是安全的，函式結束後資料還在。

`Add` 用 `seen` 記住出現過的路徑，重複的不加：

```go
func (s *Scanner) Add(f File) bool {
	if s.seen[f.Path] { // 不存在的 key 讀到 false
		return false
	}
	s.seen[f.Path] = true
	s.Files = append(s.Files, f)
	return true
}
```

`map[string]bool` 當成集合用，等於 Python 的 `set`。`s.Files = append(...)` 會換掉欄位的值，所以這裡一定要用 pointer receiver。

`seen` 是小寫開頭，代表別的 package 看不到，第 7 課會細講。

## 6. 組合：把 struct 嵌進另一個

```go
type IndexedFile struct {
	File       // 只寫型別、不寫欄位名稱，叫做嵌入（embedding）
	ChunkCount int
}

idx := IndexedFile{
	File:       File{Path: "c.docx", Size: 2048},
	ChunkCount: 12,
}
fmt.Println(idx.Path, idx.Ext(), idx.ChunkCount) // c.docx .docx 12
```

`idx.Path` 是 `idx.File.Path` 的簡寫，`File` 的 method 也能直接呼叫。

這不是繼承：`IndexedFile` 是「裡面有一個 File」，不是「一種 File」。參數要 `File` 的函式不能直接傳 `idx`，要傳 `idx.File`。

## 7. 用 == 比較 struct

```go
a := File{Path: "x.txt", Size: 1}
b := File{Path: "x.txt", Size: 1}
fmt.Println(a == b) // true，比的是每個欄位的內容
```

所有欄位都能比較時才可以用 `==`。裡面有 slice 或 map 就會編譯失敗（cannot be compared）。比較兩個 pointer 時，比的是「是不是指向同一份」，不是內容。

## 常見坑

1. **該用 pointer receiver 卻用了 value**：不會報錯，但修改沒有生效。
2. **在 `range` 裡改 struct**：`for _, f := range files { f.Size = 0 }` 改的是複本。要用 `for i := range files { files[i].Size = 0 }`。
3. **直接改 map 裡的 struct 欄位**：`m["a"].Size = 3` 會編譯失敗。先取出來、改完再放回去，或改用 `map[string]*File`。
4. **忘了初始化 map 欄位**：寫入時 panic。在 `NewXxx` 裡 `make`。
5. **用 nil pointer 存取欄位**：panic。會回傳 pointer 的函式，先檢查 `err` 再用。
6. **多行初始化漏了最後的逗號**：編譯失敗。
7. **以為複製 struct 就完全獨立**：裡面的 slice、map 還是共用的。

## 練習 exercise05（只給思路，不給解答）

寫 `Document` 和 `Library`，把這一課的東西串起來。

1. **`Document`**：`Ext()` 只讀，`AddTag` 會修改，照題目指定各用一種 receiver。`AddTag` 要先檢查標籤有沒有出現過，可以用 `for` 找，也可以查 `slices.Contains` 怎麼用。
2. **`Library`**：想清楚裡面的 `[]Document` 需不需要在 `NewLibrary` 初始化（對照第 5 節的 `Files` 和 `seen`）。
3. **`Add`**：路徑重複時回傳錯誤，用第 4 課的 `%w` 把路徑和 `ErrDuplicate` 包在一起。
4. **`ByExt`**：建一個新的 slice，走訪時符合的就 append，順序自然和加入順序相同。
5. **思考題**：`AddTag` 改用 value receiver 會怎樣？先自己猜，再實際改了跑一次。想原因時，把第 3 節和第 3 課的「append 要接回原變數」放在一起看。

預期輸出：

```text
docs/規格書.PDF 副檔名 .pdf，標籤 [規格 2026]
加入失敗： docs/規格書.PDF：路徑重複
總大小： 6264
PDF： docs/規格書.PDF
PDF： docs/報價單.pdf
```

檢查點：總大小是 6264，代表重複的那份（Size 為 1）沒有被算進去。

```powershell
go run ./exercise05
go vet ./...
gofmt -l .
```

## 自我檢查

1. `g := f` 之後改 `g.Size`，`f.Size` 會變嗎？Python 的物件呢？
2. value receiver 和 pointer receiver 差在哪？各舉一個適合的 method。
3. `&f` 和 `*File` 分別是什麼意思？
4. 為什麼 `NewScanner` 要初始化 `seen`，卻不用初始化 `Files`？
5. 嵌入和繼承有什麼不同？
6. 為什麼 `for _, f := range files` 裡改 `f` 沒有效果？

## 一句話總結

struct 裝資料、method 加行為；struct 預設是複製，要改本尊就用 pointer。下一課：interface。
