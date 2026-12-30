# Go 第 3 課講義：slice 與 map

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson03/main.go` 與 `go-basics/exercise03/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson03`

## 這一課要學會什麼

1. slice 的建立、`append`、`len`/`cap`，以及切片共用記憶體的陷阱。
2. 用 `range` 走訪 slice，把文字切成固定大小的 chunk。
3. map 的讀寫、comma-ok 判斷、計數，以及 range 順序隨機的處理方式。

這一課的東西在 nas-doc-search 會直接用到：掃描到的檔案清單是 slice、路徑對 hash 是 map、文件切 chunk 是向量化前的標準步驟。

## 1. slice：可以長大的清單

像 Python 的 list，但所有元素型別必須相同：

```go
var empty []string                  // 零值是 nil，長度 0，可以直接 append
files := []string{"a.pdf", "b.txt"} // 直接給初始值

// append 會「回傳」新的 slice，一定要接回原變數
// Python：files.append("c.md")      ← 原地修改
// Go    ：files = append(files, "c.md")
files = append(files, "c.md")
files = append(files, "d.docx", "e.png") // 一次加多個
```

兩個關鍵觀念：

- **`append` 的回傳值一定要接**。單獨一行 `append(files, "c.md")` 會編譯失敗（value ... is not used）。要接回來有兩個原因：原變數的長度不會自己改變，不接就看不到新元素；空間不夠時 `append` 還會換一塊更大的記憶體，只有回傳的 slice 指向新的位置。
- **長度（len）和容量（cap）**：len 是現在有幾個元素，cap 是底層已經預留的空間。已知大概數量時用 `make` 先預留，append 時比較不用一直搬家：

```go
supported := make([]string, 0, len(files)) // 長度 0、容量 len(files)
```

`make` 的第二個參數是長度，第三個是容量。漏寫中間的 `0` 意思就變了：

```go
m := make([]string, 2) // 長度 2，裡面已經有兩個空字串
m = append(m, "a")     // 接在後面，結果是 ["" "" "a"]
```

nil slice（`var empty []string`）長度是 0、可以直接 append，不需要先初始化。這點和 map 不同，見第 5 節。

### 用索引讀寫

`files[0]` 讀第一個，`files[0] = "x.pdf"` 改第一個，最後一個是 `files[len(files)-1]`。Go 沒有 Python 的 `files[-1]`。

索引超出範圍時程式會 **panic**：印出錯誤訊息後中斷，類似 Python 沒接住的 IndexError。這門課之後還會看到幾種會 panic 的操作，意思都是「執行到這裡就掛掉」，編譯時不一定抓得到。

## 2. range slice

同時拿到 index 和值，等於 Python 的 `enumerate`：

```go
for i, f := range files {
	fmt.Println(i, f)
}

// 不需要 index 時用 _ 丟掉（宣告了不用會編譯失敗，_ 是例外）
for _, f := range files {
	ext := strings.ToLower(filepath.Ext(f))
	if ext == ".pdf" || ext == ".txt" || ext == ".md" || ext == ".docx" {
		supported = append(supported, f)
	}
}
```

`range` 給你的 `f` 是一份**複製品**，改它不會影響 slice。要改內容得透過索引：

```go
for i := range files { // 只寫一個變數時，拿到的是索引
	files[i] = strings.ToLower(files[i])
}
```

注意 `for x := range files` 的 `x` 是索引，不是值。Python 的 `for x in files` 要寫成 `for _, x := range files`。

## 3. 切片 s[a:b]：含頭不含尾，但不複製

寫法和 Python 一樣：`files[1:3]` 拿索引 1、2，`files[:2]` 從頭拿兩個，`files[3:]` 從索引 3 拿到最後。但有兩點不同：Go 的切片**不會複製，和原本的 slice 共用同一塊記憶體**；範圍超出容量（cap）時會 panic，不像 Python 會自動縮到尾端。

```go
part := files[:2]
part[0] = "改掉了.pdf"
fmt.Println(files[0]) // 原本的 files 也被改了！

// 需要獨立副本時用 slices.Clone
safe := slices.Clone(files[:2])
safe[0] = "只改副本.pdf" // 不影響 files
```

Python 的 `files[:2]` 本來就是副本，從 Python 過來最容易在這裡踩坑：以為切出來改了沒事，結果原資料被改掉。

對切片 `append` 也會有同樣的問題：

```go
letters := []string{"A", "B", "C"}
head := letters[:2]
head = append(head, "X")
fmt.Println(letters) // [A B X]，原本的 C 被蓋掉了
```

`head` 後面還有預留空間（就是 `C` 的位置），所以 `append` 直接寫進去。只是要讀，切片就夠用；切出來之後還要改或 append，先 `slices.Clone`。

## 4. 實戰：把文字切成固定大小的 chunk

```go
words := strings.Fields("地端 AI 文件 搜尋 系統 把 文件 切成 小塊 再 做 向量化")
const chunkSize = 5
for start := 0; start < len(words); start += chunkSize {
	end := min(start+chunkSize, len(words)) // min 是內建函式（Go 1.21+）
	fmt.Printf("chunk %d：%v\n", start/chunkSize, words[start:end])
}
```

- `strings.Fields` 用空白切字串，自動處理連續空白。
- 三段式 for 的步進是 `start += chunkSize`，不是 `start++`。
- `min(start+chunkSize, len(words))` 保證最後一塊不會超出範圍。這裡有 12 個詞、每塊 5 個，所以三塊是 5、5、2 個。總數不是 chunkSize 倍數時，最後一塊比較小，這是正確行為。
- `start/chunkSize` 是整數除法（第 1 課），0、5、10 除以 5 剛好得到編號 0、1、2。
- 這個迴圈就是第 4 課練習 `splitChunks` 的核心。

## 5. map：key → value 對照表

像 Python 的 dict，key 和 value 型別固定：

```go
hashes := map[string]string{
	"docs/a.pdf": "aaa111",
	"docs/b.txt": "bbb222",
}
hashes["notes/c.md"] = "ccc333" // 新增或覆蓋
delete(hashes, "docs/b.txt")    // key 不存在也不會報錯
```

`map[string]string` 的中括號裡是 key 的型別，後面是 value 的型別。`len(hashes)` 是有幾組資料。

### 讀不存在的 key：回傳零值，不報錯

```go
fmt.Printf("不存在的 key：%q\n", hashes["nope.pdf"]) // 印出 ""
```

Python 的 `d["x"]` 會 KeyError，Go 比較像 `d.get("x", "")`。但這樣分不出「真的不存在」和「存在但值剛好是空字串」，所以有 comma-ok：

```go
if h, ok := hashes["docs/a.pdf"]; ok {
	fmt.Println("找到了，hash =", h)
}
if _, ok := hashes["nope.pdf"]; !ok {
	fmt.Println("nope.pdf 不在 map 裡")
}
```

讀 map 時可以多接一個 `bool`，慣例取名 `ok`：key 存在是 `true`，不存在是 `false`。這裡用的是第 2 課的「if 初始化敘述」，分號前讀取，分號後判斷。第一段等於 Python 的 `if "docs/a.pdf" in hashes:`。

### nil map 可以讀、不能寫

```go
var bad map[string]int
// bad["x"] = 1 // panic: assignment to entry in nil map

counts := make(map[string]int) // 要寫入就用 make 或字面值建立
```

這是 slice 和 map 的重要差別：nil slice 可以 append，nil map 寫入直接 panic。nil map 的讀取、`len`、`range`、`delete` 都沒問題，只有寫入不行。

## 6. 用 map 計數

int 零值是 0，所以可以直接 `++`，不用先檢查 key 存不存在：

```go
for _, f := range []string{"a.PDF", "b.pdf", "c.md", "d.txt", "e.md", "f.pdf"} {
	counts[strings.ToLower(filepath.Ext(f))]++
}
// counts = map[.md:2 .pdf:3 .txt:1]
```

Python 要寫 `counts[ext] = counts.get(ext, 0) + 1`，Go 一行搞定，靠的就是零值設計（第 1 課）。

## 7. range map：順序是隨機的

每次跑順序都可能不同，這是 Go 故意設計的，避免程式依賴 map 順序。需要固定順序時：先把 key 收集起來排序，再依序讀。

```go
keys := make([]string, 0, len(counts))
for ext := range counts { // 只要 key 時可以省略 value
	keys = append(keys, ext)
}
slices.Sort(keys)
for _, ext := range keys {
	fmt.Printf("（排序後）%s：%d 個\n", ext, counts[ext])
}
```

`slices.Sort` 會直接改原本的 slice，沒有回傳值，像 Python 的 `keys.sort()`，不要寫成 `keys = slices.Sort(keys)`。

直接 `fmt.Println(counts)` 印整個 map 時，fmt 會幫你依 key 排好；順序不固定的是 `range`。

只要輸出要給人看、或要和預期結果比對，就先排序。練習 03 的副檔名統計，以及新增、修改、刪除三份清單，都是排序後才印。

## 常見坑

1. **`append` 沒接回傳值**：`append(files, x)` 單獨一行會編譯失敗。寫成 `files = append(files, x)`。
2. **以為切片是副本**：`part := files[:2]` 改 part 會連 files 一起改，append 也可能蓋掉後面的元素。要副本用 `slices.Clone`。
3. **nil map 寫入**：`var m map[string]int` 之後 `m["x"] = 1` 直接 panic。宣告 map 時就用 `make` 或字面值。
4. **用零值判斷 key 存不存在**：值剛好是 `""` 或 `0` 時會誤判。判斷存在用 comma-ok。
5. **依賴 map 的 range 順序**：順序隨機，輸出不穩定、測試會時好時壞。要固定順序先收集 key 排序。
6. **chunk 最後一塊越界**：總數不是 chunkSize 的倍數時，`words[start:start+chunkSize]` 會在最後一塊超出範圍，可能 panic，也可能在還有預留容量時多拿到不該有的元素。用 `min` 夾住上界。總數剛好整除時不會出錯，所以測試時兩種都要試。
7. **`make([]string, n)` 之後又 append**：前面會多出 n 個空字串。要預留空間寫 `make([]string, 0, n)`。
8. **改 `range` 拿到的值**：改到的是複製品。要改原本的元素用 `files[i] = ...`。
9. **大括號放錯位置**：後面的排序和列印被包進 `for` 裡，同一段就會重複印很多次。輸出重複時，先檢查迴圈在哪裡結束。

## 練習 exercise03 回顧（已完成）

練習模擬「重新掃描資料夾後，比對哪些檔案變了」，這正是 nas-doc-search 增量索引的核心邏輯：

1. **篩選支援格式**：走訪 `scanned`，副檔名轉小寫比對，支援的 append 到 `supported`（先用 `make` 預留容量），印「支援 5 / 總共 7」。
2. **副檔名計數**：`counts[ext]++` 統計，收集 key 排序後依序印出，所以輸出是 `.docx`、`.md`、`.pdf`、`.txt` 的字母序。
3. **新舊 hash 比對**：走訪 `newHashes`，用 comma-ok 查 `oldHashes`：查不到是「新增」，查到但 hash 不同是「修改」；「刪除」的檔案不在 `newHashes` 裡，必須另外走訪 `oldHashes` 才找得到。三個 slice 印出前都先 `slices.Sort`。

預期輸出：

```text
支援 5 / 總共 7
.docx：1 個
.md：1 個
.pdf：2 個
.txt：1 個
新增： [docs/報價單.pdf notes/readme.txt]
修改： [docs/會議紀錄.docx]
刪除： [docs/已刪除.pdf]
```

檢查點：「刪除」為什麼要另外走訪舊的？因為只走訪新的，永遠看不到已經消失的檔案。增量同步漏掉刪除，是很常見的 bug。

```powershell
go run ./exercise03
go vet ./...
gofmt -l .
```

## 自我檢查

1. `append` 為什麼一定要把回傳值接回原變數？
2. `part := files[:2]` 之後改 `part[0]`，`files[0]` 會變嗎？怎麼拿到獨立副本？
3. nil slice 和 nil map，哪些操作可以做、哪些會 panic？
4. comma-ok 解決了什麼問題？什麼時候可以不用它？
5. 為什麼 range map 的順序是隨機的？需要固定順序時怎麼做？
6. 切 chunk 時 `min` 那一行拿掉，什麼情況下會出錯？

## 一句話總結

slice 用 `append` 接回傳值、切片共用記憶體要小心；map 靠零值計數、comma-ok 判斷存在、輸出前先排序 key。下一課：函式、多回傳值、error 處理。
