# Go 第 9 課講義：goroutine、channel、sync.WaitGroup

> 教材來源：`hsjinde/learn-go` 的 `go-basics/lesson09/main.go` 與 `go-basics/exercise09/main.go`
> 執行範例：在 `go-basics` 目錄下 `go run ./lesson09`（輸出順序每次可能不同，這是正常的）

## 這一課要學會什麼

1. 用 `go` 開 goroutine，用 `sync.WaitGroup` 等它們做完。
2. 用 channel 在 goroutine 之間傳資料，知道誰該 `close`、什麼時候 `close`。
3. 共享資料時用 `sync.Mutex` 保護。
4. 寫出 worker pool，限制同時處理的數量。
5. 用 `select` 做 timeout，並看懂 deadlock 訊息。

nas-doc-search 掃描到上千個檔案後，要同時抽文字、算 embedding。但一次開一千個會把 NAS 的 CPU、記憶體和 API 額度用光，所以會用第 4 節的 worker pool 控制數量。

## 為什麼這樣設計

| | Python | Go |
|---|---|---|
| 開一個並行工作 | `executor.submit(f)`、`asyncio.create_task` | `go f()` |
| 用到多顆 CPU | 一般 Python 有 GIL，通常要用 multiprocessing | 直接支援 |
| 函式要改寫嗎 | asyncio 要整條呼叫鏈都寫 `async` | 一般函式就可以 |
| 傳資料 | `queue.Queue` | channel，語言內建 |
| 等全部做完 | `concurrent.futures.wait` | `sync.WaitGroup` |
| 鎖 | `threading.Lock` | `sync.Mutex` |

goroutine 很輕量，開上萬個也沒問題。真正的限制通常是你在 goroutine 裡做的事，例如開檔案、呼叫 API。

## 1. goroutine 與 WaitGroup

在函式呼叫前加 `go`，它就會在背景執行，程式不等它、直接往下跑。

**`main` 結束時，還沒做完的 goroutine 會直接被中斷。** 所以需要 `WaitGroup` 等它們：

```go
var wg sync.WaitGroup
for _, f := range files {
	wg.Go(func() {
		fmt.Println("處理完", f)
	})
}
wg.Wait() // 停在這裡，直到全部做完
```

`WaitGroup` 是一個計數器。`wg.Go`（Go 1.25 起）會開一個 goroutine，並自動處理加一和減一。舊程式碼和網路文章常見的是手動寫法，效果一樣：

```go
wg.Add(1) // 開之前加一
go func() {
	defer wg.Done() // 做完減一
	fmt.Println("處理完", f)
}()
```

最後的 `()` 是「立刻呼叫這個匿名函式」。

印出來的順序不固定，不能假設先開的先做完。

> 你可能會在舊文章看到要在迴圈裡寫 `f := f`。Go 1.22 起每一圈的 `f` 都是新的變數，不用再這樣寫。

## 2. channel：傳資料的管道

```go
ch := make(chan string) // 傳 string 的 channel
go func() {
	for _, f := range files[:3] {
		ch <- f // 送進去
	}
	close(ch) // 送完了
}()
for f := range ch { // 一直收，直到 channel 被關閉而且收完
	fmt.Println("收到", f)
}
```

箭頭的方向就是資料的方向：`ch <- f` 是送，`v := <-ch` 是收。

### 沒有緩衝的 channel 會互相等待

`make(chan string)` 沒有緩衝。送的人會停住，直到有人來收；收的人也會停住，直到有人送。所以送和收必須在不同的 goroutine，寫在同一個就會永遠卡住：

```go
ch := make(chan int)
ch <- 1 // 沒有人在收，卡死
```

```text
fatal error: all goroutines are asleep - deadlock!
```

### 有緩衝的 channel

```go
buf := make(chan int, 2) // 可以先放 2 個
buf <- 1
buf <- 2                        // 還不會卡住，放第 3 個才會
fmt.Println(len(buf), cap(buf)) // 2 2
```

### close 的規則

- `close` 的意思是「不會再送了」。`range ch` 要等到 close 才會結束。
- **由送的那一方關**，而且只關一次。收的人不知道還有沒有資料要來。
- 關閉後再送會 panic（send on closed channel），重複關也會 panic（close of closed channel）。
- 關閉後還可以收，先把剩下的收完，之後拿到的都是零值。用 comma-ok 分辨：`v, ok := <-ch`，`ok` 是 `false` 代表已經關閉且收完了。
- 沒有人在 `range` 它的話，不關也沒關係。close 是通知，不是釋放資源。

## 3. Mutex：保護共享資料

多個 goroutine 同時寫同一個 map，程式可能直接中斷：`fatal error: concurrent map writes`。用鎖確保一次只有一個在寫：

```go
var mu sync.Mutex
counts := make(map[string]int)
var wg sync.WaitGroup
for _, f := range files {
	wg.Go(func() {
		words := extract(f) // 花時間的工作放在鎖外面
		mu.Lock()           // Python：with lock:
		counts[f] = words
		mu.Unlock()
	})
}
wg.Wait()
```

鎖住的範圍越小越好。如果把 `extract` 也放進 `Lock` 和 `Unlock` 之間，一次就只有一個在處理，等於沒有並行。

### 不只 map，一般變數也要保護

`n++` 看起來是一個動作，實際上是「讀、加、寫」三步。1000 個 goroutine 各加 100 次，沒上鎖時得到的常常不到 100000，而且每次不一樣。這叫 data race，麻煩的是它**不一定會報錯，只是結果不對**。

Go 有內建的檢查工具：`go run -race ./lesson09`。在 Windows 上它需要 cgo 和 C 編譯器，你目前的環境沒有開啟（`CGO_ENABLED=0`），會看到 `-race requires cgo`。之後可以在 Linux 上跑。

### channel 還是 Mutex？

- 把工作或結果**交給別人**：用 channel。
- 大家要**讀寫同一份資料**：用 Mutex。

## 4. worker pool：限制同時處理的數量

這是本課的重點。固定開 3 個 worker，從同一個 channel 拿任務：

```text
派工 ──jobs──▶ worker 0 ─┐
              worker 1 ─┼─results──▶ main 收結果
              worker 2 ─┘
```

```go
const numWorkers = 3
jobs := make(chan string)
results := make(chan Result)

// 1. 開 worker：不斷從 jobs 拿任務，直到 jobs 被關閉
var workers sync.WaitGroup
for range numWorkers {
	workers.Go(func() {
		for path := range jobs {
			results <- Result{Path: path, Words: extract(path)}
		}
	})
}

// 2. 派工：送完就關閉 jobs
go func() {
	for _, f := range files {
		jobs <- f
	}
	close(jobs)
}()

// 3. 等所有 worker 結束，再關閉 results
go func() {
	workers.Wait()
	close(results)
}()

// 4. main 收結果，直到 results 被關閉
var all []Result
for r := range results {
	all = append(all, r)
}
```

每個任務只會被一個 worker 拿到。worker 只有 3 個，所以同時處理的數量最多就是 3。

結束的過程是一個接一個：

1. 任務送完，`close(jobs)`。
2. worker 的 `range jobs` 結束，三個 worker 都離開。
3. `workers.Wait()` 等到了，`close(results)`。
4. `main` 的 `range results` 結束，程式往下走。

少了任何一個 close，後面的人就會一直等下去。

### 為什麼派工和等待都要另開 goroutine

`main` 必須盡快開始收結果。如果 `main` 自己先派完全部的工，worker 做完第一批後，`results` 沒有人收，worker 就卡住；worker 卡住，`jobs` 就沒有人拿，`main` 也卡住，大家互相等，形成 deadlock。`workers.Wait()` 放在 `main` 收結果之前也是同樣的問題。

`all` 只有 `main` 在寫，所以不需要鎖。這就是「用溝通來共享記憶體」：資料透過 channel 交給一個人保管。

### 固定輸出順序

完成順序不固定，要給人看或比對時先排序：

```go
slices.SortFunc(all, func(a, b Result) int { return cmp.Compare(a.Path, b.Path) })
```

`cmp.Compare` 可以比較字串和數字，回傳負數、0 或正數，用途和第 7 課的 `strings.Compare` 相同。

## 5. select：同時等好幾個 channel

```go
select {
case r := <-slow:
	fmt.Println("拿到：", r)
case <-time.After(50 * time.Millisecond):
	fmt.Println("等太久，放棄（timeout）")
}
```

`select` 長得像 `switch`，但每個 case 是一個 channel 操作，哪個先準備好就執行哪個。`time.After` 會回傳一個 channel，時間到就送出一個值，所以很適合做 timeout。

`select` 只執行一次。要持續等就包在 `for` 裡，這時 `break` 只會離開 `select`，和第 2 課 `switch` 的情況相同。

timeout 只是「不等了」，背景的 goroutine 並不會停下來。範例裡的 `slow` 之後沒有人收，那個 goroutine 會一直卡著，叫 goroutine leak。範例馬上就結束所以沒有影響，長時間執行的伺服器要用 `context` 通知它停止，做專案時會用到。

## 常見坑

1. **忘了 `wg.Wait()`**：`main` 先結束，工作沒做完，也沒有錯誤訊息。
2. **忘了 `close`**：收的那邊的 `range` 不會結束，最後 deadlock。
3. **在收的那邊 `close`，或關兩次**：panic。
4. **送和收寫在同一個 goroutine**：沒有緩衝的 channel 會 deadlock。
5. **共享變數沒上鎖**：結果偶爾不對，很難重現。
6. **`Lock` 之後忘了 `Unlock`**：其他人永遠拿不到鎖。中間有多個 `return` 時，用 `defer mu.Unlock()`。
7. **每個檔案開一個 goroutine**：沒有限制數量。用 worker pool。
8. **複製 `Mutex` 或 `WaitGroup`**：傳進函式要用 pointer，否則各自拿到不同的一份。`go vet` 會提醒。

看到 deadlock 訊息時，先看 goroutine 後面的說明：`[chan send]` 是送出去沒人收，`[chan receive]` 是等不到資料，常常是忘了 close。

## 練習 exercise09（只給思路，不給解答）

用 worker pool 同時算 hash，最多 3 個同時跑。`fakeHash` 會記錄同時執行的最高紀錄，用來檢查你有沒有真的限制住。

1. **先畫圖**：把第 4 節的圖換成這題的資料，標出誰送、誰收、誰關。
2. **一步一步加**：先只開 worker 和派工，再加上收結果，最後才處理 `close(results)`。
3. **結果收進 map**：只有 `main` 在寫這個 map 時，需不需要 Mutex？
4. **排序後印出**：第 3 課的「收集 key → 排序 → 讀 map」。
5. **實驗**：照題目把 `numWorkers` 改成 5，再分別拿掉兩個 `close`，記下看到的訊息，對照第 4 節的結束過程想原因。

預期輸出的最後一行：

```text
處理 10 個檔案，同時最多 3 個
```

檢查點：peak 是 10 代表沒有限制數量，是 1 代表沒有同時跑。完整的預期輸出在 `exercise09/main.go` 開頭。

```powershell
go run ./exercise09
go vet ./...
gofmt -l .
```

## 自我檢查

1. 沒有 `wg.Wait()` 會發生什麼事？
2. 沒有緩衝的 channel，送的人什麼時候會停住？
3. channel 應該由誰關閉？關閉後還能送嗎？還能收嗎？
4. 什麼時候用 channel，什麼時候用 Mutex？
5. worker pool 為什麼能限制同時處理的數量？
6. `workers.Wait()` 為什麼要放在另一個 goroutine 裡？

## 一句話總結

`go` 開工作、`WaitGroup` 等結束、channel 傳資料、`Mutex` 保護共享資料；要限制數量就用 worker pool。下一課：net/http 與 JSON。
