# Go 第 8 課講義：檔案操作、filepath.Join、filepath.WalkDir

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson08/main.go` 與 `go-basics/exercise08/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson08`（只在暫存資料夾建立假檔案，結束後自動刪除）

## 這一課要學會什麼

1. 用 `filepath.Join` 組路徑，Windows 和 Linux 都能用。
2. 建立資料夾、讀寫檔案，並處理每一個錯誤。
3. 用 `os.Open` + `defer Close` + `bufio.Scanner` 逐行讀檔。
4. 用 `filepath.WalkDir` 掃描整個資料夾，跳過不需要的部分。

nas-doc-search 階段 1 就是掃描 NAS 資料夾，拿到每個檔案的路徑、大小、修改時間，再存進 SQLite。這一課的 `scan` 就是雛形。

## 為什麼這樣設計

| | Python | Go |
|---|---|---|
| 自動關檔 | `with open(...) as f:` | `os.Open` 之後 `defer f.Close()` |
| 組路徑 | `os.path.join` / `Path / "a"` | `filepath.Join` |
| 走訪資料夾 | `os.walk`，用 for 迴圈接 | `filepath.WalkDir`，給它一個函式 |
| 檔案不存在 | 丟出 `FileNotFoundError` | 回傳 `error`，用 `errors.Is` 判斷 |

檔案操作幾乎每一步都可能失敗：沒權限、磁碟滿了、檔案剛好被刪掉。所以這一課的 `if err != nil` 特別多。

## 1. 用 filepath.Join 組路徑

```go
docsDir := filepath.Join(root, "docs", "2026")
```

Windows 用 `\`，Linux 用 `/`。`Join` 會依照執行的作業系統選擇，也會整理多餘的斜線。你在 Windows 開發、部署到 Linux，自己拼字串很容易出錯。

常用的路徑工具：

| 函式 | 用途 | 範例 |
|---|---|---|
| `filepath.Base(p)` | 取檔名 | `docs/a.txt` → `a.txt` |
| `filepath.Dir(p)` | 取所在資料夾 | `docs/a.txt` → `docs` |
| `filepath.Ext(p)` | 取副檔名 | `docs/a.txt` → `.txt` |
| `filepath.Rel(root, p)` | 轉成相對於 root 的路徑 | 像 `os.path.relpath` |
| `filepath.ToSlash(p)` | 系統分隔符號換成 `/` | 存資料庫、顯示時用 |
| `filepath.FromSlash(p)` | `/` 換成系統分隔符號 | 要拿去開檔時用 |

存進資料庫的路徑統一用 `/`，在哪個系統掃描結果都一樣。

## 2. 暫存資料夾與建立資料夾

```go
root, err := os.MkdirTemp("", "lesson08-*") // * 會換成隨機文字
if err != nil {
	fmt.Println("建立暫存資料夾失敗：", err)
	return
}
defer os.RemoveAll(root) // main 結束時刪掉整個資料夾

if err := os.MkdirAll(docsDir, 0o755); err != nil {
	fmt.Println("建立資料夾失敗：", err)
	return
}
```

- 第一個參數給 `""`，代表使用系統的暫存位置。
- `os.MkdirAll` 會把中間缺少的資料夾一起建好，已經存在也不會報錯，等於 `os.makedirs(..., exist_ok=True)`。
- `0o755` 是八進位的 Linux 權限：擁有者可讀寫執行，其他人可讀和執行。檔案常用 `0o644`。Windows 上大致可以忽略。
- `os.RemoveAll` 會**連同內容直接刪除，不會進資源回收筒**。只對自己建立的暫存資料夾使用。

`defer` 要放在錯誤檢查之後。建立失敗時沒有東西可以清理。

## 3. 一次讀寫整個檔案

```go
// Python：Path(p).write_text(s)
err := os.WriteFile(path, []byte(content), 0o644)

// Python：Path(p).read_text()
data, err := os.ReadFile(path)
fmt.Println(string(data))
```

檔案內容的型別是 `[]byte`（一串位元組）。字串和它互轉要明寫：`[]byte(字串)`、`string(資料)`。

`WriteFile` 有兩個要注意的地方：

- 檔案已經存在時，原本的內容會被**整個覆蓋**。
- 所在的資料夾不存在時會失敗，它不會幫你建。先 `os.MkdirAll(filepath.Dir(path), 0o755)`。

`info.Size()` 和 `len(data)` 都是 bytes，不是字數。`"第一行\n"` 是 10 bytes：三個中文字各 3 bytes，加上一個換行。

### 判斷檔案不存在

```go
// Python：except FileNotFoundError:
if _, err := os.ReadFile(path); errors.Is(err, fs.ErrNotExist) {
	fmt.Println("檔案不存在")
}
```

`fs.ErrNotExist` 是標準庫準備好的 sentinel error，用法和第 4 課自己定義的一樣。`fs` 來自 `io/fs`。

## 4. 逐行讀檔

`ReadFile` 會把整個檔案放進記憶體。檔案大、或只需要逐行處理時，改用這個寫法：

```go
func countLines(path string) (int, error) {
	f, err := os.Open(path)
	if err != nil {
		return 0, err
	}
	defer f.Close()

	n := 0
	sc := bufio.NewScanner(f)
	for sc.Scan() {
		n++ // 需要內容時用 sc.Text()，拿到的是不含換行的這一行
	}
	return n, sc.Err()
}
```

1. `os.Open` 開檔（只能讀），失敗就回傳。
2. 緊接著 `defer f.Close()`，之後不管從哪裡 `return` 都會關檔。
3. `sc.Scan()` 每次讀一行，讀到就回傳 `true`，沒有了回傳 `false`。
4. `Scan()` 出錯時也是回傳 `false`，所以迴圈結束後要看 `sc.Err()`，才分得出「讀完了」和「讀到一半壞了」。

`bufio.Scanner` 預設一行最多大約 64 KB，超過會停下來，`sc.Err()` 是 `token too long`。這也是一定要檢查 `sc.Err()` 的原因。

## 5. 用 WalkDir 掃描資料夾

`WalkDir` 每遇到一個檔案或資料夾，就呼叫一次你給的函式：

```go
func scan(root string) ([]File, error) {
	var files []File
	err := filepath.WalkDir(root, func(path string, d fs.DirEntry, err error) error {
		if err != nil {
			return err // 1. 先檢查：這個路徑讀不到
		}
		if d.IsDir() { // 2. 資料夾
			if strings.HasPrefix(d.Name(), ".") && path != root {
				return filepath.SkipDir
			}
			return nil
		}

		info, err := d.Info() // 3. 檔案：拿大小和修改時間
		if err != nil {
			return err
		}
		rel, err := filepath.Rel(root, path)
		if err != nil {
			return err
		}
		files = append(files, File{
			Path:    filepath.ToSlash(rel),
			Size:    info.Size(),
			ModTime: info.ModTime(),
		})
		return nil
	})
	if err != nil {
		return nil, fmt.Errorf("掃描 %s：%w", root, err)
	}
	return files, nil
}
```

函式的三個參數：

| 參數 | 內容 |
|---|---|
| `path` | 目前的路徑，開頭包含 `root` |
| `d` | 這個項目的基本資訊：`d.Name()`、`d.IsDir()`、`d.Info()` |
| `err` | 讀取這個路徑時發生的錯誤 |

函式的回傳值決定接下來怎麼走：

| 回傳 | 效果 |
|---|---|
| `nil` | 繼續 |
| `filepath.SkipDir`（目前是資料夾） | 跳過這個資料夾和裡面全部內容 |
| 其他錯誤 | 整個掃描停止，`WalkDir` 回傳這個錯誤 |

幾個細節：

- **第一件事一定是檢查 `err`**。root 不存在時 `d` 會是 `nil`，先呼叫 `d.IsDir()` 就會 panic。
- 裡面的匿名函式可以直接使用外面的 `files`，這叫 closure，Python 的巢狀函式也做得到。
- `path != root` 是為了避免 root 自己以 `.` 開頭時，一開始就被整個跳過。
- 裡面的 `return` 只離開匿名函式，不會離開 `scan`。
- 範例遇到讀不到的路徑就整個停下來。真正掃 NAS 時，可能會改成記 log 後 `return nil` 繼續。

`WalkDir` 會依字母順序走訪每個資料夾的內容。範例最後還是用 `slices.SortFunc`（第 7 課）排序一次，確保輸出固定。

## 常見坑

1. **自己拼路徑**：`root + "\\" + name` 到 Linux 就壞了。用 `filepath.Join`。
2. **先 `defer` 才檢查 `err`**：順序是開檔、檢查 `err`、`defer Close`。
3. **忘了 `Close`**：檔案會一直被佔用。在 Windows 上，還沒關的檔案通常刪不掉，`RemoveAll` 會失敗。
4. **在迴圈裡 `defer`**：`defer` 要到函式結束才執行，迴圈跑一千次就同時開著一千個檔案。把開檔和處理抽成一個函式，像 `countLines` 這樣。
5. **沒檢查 `sc.Err()`**：讀到一半失敗，卻當成正常結束。
6. **對檔案回傳 `SkipDir`**：同一個資料夾剩下的檔案會全部被跳過。要略過單一檔案，回傳 `nil`。
7. **寫檔前沒建資料夾**：`WriteFile` 失敗，錯誤符合 `fs.ErrNotExist`。
8. **`os.Exit` 和 `log.Fatal` 不會執行 `defer`**：暫存資料夾就留著了。範例在 `main` 用印出錯誤加 `return`。

## 練習 exercise08（只給思路，不給解答）

建立假資料夾、掃描、統計，等於階段 1 掃描功能的雛形。

1. **寫入 samples**：每個檔案依序做「`FromSlash` → `Join` → 建資料夾 → 寫檔」。資料夾用 `filepath.Dir` 從完整路徑取得。
2. **掃描**：先把上面的 `scan` 看懂，自己重寫一次。判斷順序建議是：錯誤 → 資料夾（要不要跳過）→ 副檔名 → 收集。
3. **跳過規則和範例不同**：這題是比對名稱 `.git` 和 `node_modules`，不是「以 `.` 開頭」。
4. **`.md` 行數**：`countLines` 需要能開檔的完整路徑，不是存進 `File` 的相對路徑，兩個別搞混。
5. **錯誤**：每一個 `err` 都要處理。匿名函式裡的錯誤往外 `return`，由 `main` 統一印出。
6. **複製範例後對齊變數**：你的 `File` 沒有 `ModTime`，判斷條件也不一樣。

預期輸出：

```text
docs/2026/會議紀錄.md（31 bytes）
docs/規格書.txt（20 bytes）
notes/待辦.md（9 bytes）
共 3 個檔案，60 bytes
.md 總行數： 4
```

檢查點：

- 出現 `web/node_modules/lib/readme.md`，代表 `SkipDir` 沒有生效。
- 路徑印出 `\`，代表少了 `filepath.ToSlash`。

```powershell
go run ./exercise08
go vet ./...
gofmt -l .
```

## 自我檢查

1. 為什麼要用 `filepath.Join`，不自己加斜線？
2. `defer f.Close()` 應該寫在哪一行之後？為什麼？
3. `os.ReadFile` 和 `bufio.Scanner` 各適合什麼情況？
4. 迴圈結束後為什麼還要檢查 `sc.Err()`？
5. 在 `WalkDir` 的函式裡，回傳 `nil`、`filepath.SkipDir`、其他錯誤，分別會怎樣？
6. 為什麼要先檢查 `err`，才能用 `d`？

## 一句話總結

路徑用 `filepath.Join`，開檔後檢查 `err` 再 `defer Close`，掃描用 `WalkDir` 並靠回傳值控制走向。下一課：goroutine 與 channel。
