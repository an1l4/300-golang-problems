## Topics 16–25 (Q101–Q200): Standard Library Deep Dive

---

## TOPIC 16: `time` Package (Q101–Q108)

### Q101. Time creation, formatting, parsing.
```go
package main

import (
	"fmt"
	"time"
)

func main() {
	now := time.Now()
	fmt.Println(now.Format("2006-01-02 15:04:05"))
	fmt.Println(now.Format(time.RFC3339))
	fmt.Println(now.Format("Mon, 02 Jan 2006"))

	t, err := time.Parse("2006-01-02", "2024-03-15")
	if err != nil { panic(err) }
	fmt.Println(t.Year(), t.Month(), t.Day())

	utc := now.UTC()
	ist, _ := time.LoadLocation("Asia/Kolkata")
	fmt.Println(now.In(ist).Format("15:04:05 MST"))
	_ = utc
}
```

### Q102. Time arithmetic — Add, Sub, Since, Until.
```go
package main

import (
	"fmt"
	"time"
)

func main() {
	now := time.Now()
	future := now.Add(48 * time.Hour)
	past := now.Add(-7 * 24 * time.Hour)

	fmt.Println("future:", future.Format("2006-01-02"))
	fmt.Println("past:", past.Format("2006-01-02"))

	diff := future.Sub(now)
	fmt.Printf("diff: %.0f hours\n", diff.Hours())

	fmt.Printf("since past: %.0f hours\n", time.Since(past).Hours())

	deadline := now.Add(30 * time.Minute)
	fmt.Printf("until deadline: %.0f minutes\n", time.Until(deadline).Minutes())
}
```

### Q103. Timers and tickers.
```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// One-shot timer
	timer := time.NewTimer(200 * time.Millisecond)
	<-timer.C
	fmt.Println("timer fired")

	// Ticker — repeat every interval
	ticker := time.NewTicker(100 * time.Millisecond)
	count := 0
	for range ticker.C {
		count++
		fmt.Println("tick", count)
		if count == 3 {
			ticker.Stop()
			break
		}
	}
}
```

### Q104. Timeout pattern with `time.After`.
```go
package main

import (
	"fmt"
	"time"
)

func slowOperation(result chan<- string) {
	time.Sleep(300 * time.Millisecond)
	result <- "done"
}

func withTimeout(timeout time.Duration) (string, error) {
	result := make(chan string, 1)
	go slowOperation(result)
	select {
	case r := <-result: return r, nil
	case <-time.After(timeout): return "", fmt.Errorf("timeout after %v", timeout)
	}
}

func main() {
	r, err := withTimeout(500 * time.Millisecond)
	fmt.Println(r, err) // "done" <nil>

	r, err = withTimeout(100 * time.Millisecond)
	fmt.Println(r, err) // "" timeout
}
```

### Q105. Measure execution time.
```go
package main

import (
	"fmt"
	"time"
)

func timeIt(label string, f func()) {
	start := time.Now()
	f()
	fmt.Printf("%s took %v\n", label, time.Since(start))
}

func expensiveOp() {
	sum := 0
	for i := 0; i < 1_000_000; i++ { sum += i }
	_ = sum
}

func main() {
	timeIt("expensiveOp", expensiveOp)

	defer func(start time.Time) {
		fmt.Printf("main took %v\n", time.Since(start))
	}(time.Now())

	time.Sleep(10 * time.Millisecond)
}
```

### Q106. Schedule recurring jobs with ticker.
```go
package main

import (
	"context"
	"fmt"
	"time"
)

func scheduleJob(ctx context.Context, interval time.Duration, job func()) {
	ticker := time.NewTicker(interval)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done(): fmt.Println("scheduler stopped"); return
		case t := <-ticker.C:
			fmt.Printf("running job at %v\n", t.Format("15:04:05.000"))
			job()
		}
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 350*time.Millisecond)
	defer cancel()
	scheduleJob(ctx, 100*time.Millisecond, func() { fmt.Println("  job done") })
}
```

### Q107. Date comparisons and ranges.
```go
package main

import (
	"fmt"
	"time"
)

func isWeekend(t time.Time) bool {
	d := t.Weekday()
	return d == time.Saturday || d == time.Sunday
}

func daysInMonth(year int, month time.Month) int {
	return time.Date(year, month+1, 0, 0, 0, 0, 0, time.UTC).Day()
}

func main() {
	now := time.Now()
	fmt.Println("Is weekend:", isWeekend(now))
	fmt.Println("Days in Feb 2024:", daysInMonth(2024, time.February)) // 29 (leap year)
	fmt.Println("Days in Feb 2023:", daysInMonth(2023, time.February)) // 28

	// Iterate over a date range
	start := time.Date(2024, 1, 1, 0, 0, 0, 0, time.UTC)
	for d := start; d.Before(start.Add(5 * 24 * time.Hour)); d = d.Add(24 * time.Hour) {
		fmt.Println(d.Format("2006-01-02 Mon"))
	}
}
```

### Q108. Unix timestamps.
```go
package main

import (
	"fmt"
	"time"
)

func main() {
	now := time.Now()
	unix := now.Unix()       // seconds since epoch
	unixMilli := now.UnixMilli()
	unixNano := now.UnixNano()

	fmt.Println("Unix:", unix)
	fmt.Println("UnixMilli:", unixMilli)
	fmt.Println("UnixNano:", unixNano)

	// Reconstruct from unix
	t := time.Unix(unix, 0)
	fmt.Println("Reconstructed:", t.Format(time.RFC3339))
}
```

---

## TOPIC 17: `io` and `bufio` Packages (Q109–Q114)

### Q109. `io.Reader` and `io.Writer` fundamentals.
```go
package main

import (
	"fmt"
	"io"
	"strings"
)

func countBytes(r io.Reader) (int, error) {
	buf := make([]byte, 512)
	total := 0
	for {
		n, err := r.Read(buf)
		total += n
		if err == io.EOF { break }
		if err != nil { return total, err }
	}
	return total, nil
}

func main() {
	r := strings.NewReader("Hello, Go io package!")
	n, _ := countBytes(r)
	fmt.Println("bytes read:", n)

	// io.Copy
	src := strings.NewReader("copy this content")
	var dst strings.Builder
	copied, _ := io.Copy(&dst, src)
	fmt.Println("copied:", copied, "content:", dst.String())
}
```

### Q110. `bufio.Scanner` for line-by-line reading.
```go
package main

import (
	"bufio"
	"fmt"
	"strings"
)

func countLines(text string) int {
	scanner := bufio.NewScanner(strings.NewReader(text))
	lines := 0
	for scanner.Scan() {
		lines++
		fmt.Println(lines, ":", scanner.Text())
	}
	return lines
}

func main() {
	text := "line one\nline two\nline three\nline four"
	total := countLines(text)
	fmt.Println("Total lines:", total)
}
```

### Q111. `bufio.Writer` for buffered output.
```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	f, _ := os.Create("buffered.txt")
	defer f.Close()

	w := bufio.NewWriter(f)
	for i := 0; i < 5; i++ {
		fmt.Fprintf(w, "Line %d\n", i+1)
	}
	// CRITICAL: flush buffer to underlying writer
	w.Flush()

	data, _ := os.ReadFile("buffered.txt")
	fmt.Print(string(data))
	os.Remove("buffered.txt")
}
```

### Q112. `io.MultiReader` and `io.MultiWriter`.
```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

func main() {
	// MultiReader — concatenate multiple readers
	r1 := strings.NewReader("Hello, ")
	r2 := strings.NewReader("World")
	r3 := strings.NewReader("!")
	multi := io.MultiReader(r1, r2, r3)
	data, _ := io.ReadAll(multi)
	fmt.Println(string(data))

	// MultiWriter — write to multiple writers simultaneously
	var buf strings.Builder
	mw := io.MultiWriter(os.Stdout, &buf)
	fmt.Fprintln(mw, "written to both stdout and buffer")
	fmt.Println("buffer contains:", buf.String())
}
```

### Q113. `io.Pipe` — synchronous in-memory pipe.
```go
package main

import (
	"fmt"
	"io"
	"strings"
)

func main() {
	pr, pw := io.Pipe()

	go func() {
		fmt.Fprintf(pw, "piped data: %d", 42)
		pw.Close()
	}()

	data, _ := io.ReadAll(pr)
	fmt.Println(string(data))

	// Real-world: compress on-the-fly
	pr2, pw2 := io.Pipe()
	go func() {
		io.Copy(pw2, strings.NewReader("original content"))
		pw2.Close()
	}()
	result, _ := io.ReadAll(pr2)
	fmt.Println(string(result))
}
```

### Q114. `bytes.Buffer` as both reader and writer.
```go
package main

import (
	"bytes"
	"encoding/gob"
	"fmt"
)

type Point struct{ X, Y int }

func main() {
	var buf bytes.Buffer

	// Write
	buf.WriteString("Hello")
	buf.WriteByte(' ')
	buf.Write([]byte("World"))
	fmt.Println(buf.String())

	// Use as gob encoder target
	var buf2 bytes.Buffer
	enc := gob.NewEncoder(&buf2)
	enc.Encode(Point{3, 4})

	var p Point
	dec := gob.NewDecoder(&buf2)
	dec.Decode(&p)
	fmt.Println("decoded:", p)
}
```

---

## TOPIC 18: `net/http` Deep Dive (Q115–Q123)

### Q115. ServeMux with multiple routes.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
)

func main() {
	mux := http.NewServeMux()

	mux.HandleFunc("GET /", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "Welcome!")
	})

	mux.HandleFunc("GET /api/users", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		users := []map[string]interface{}{
			{"id": 1, "name": "Alice"},
			{"id": 2, "name": "Bob"},
		}
		json.NewEncoder(w).Encode(users)
	})

	mux.HandleFunc("POST /api/users", func(w http.ResponseWriter, r *http.Request) {
		var body map[string]interface{}
		json.NewDecoder(r.Body).Decode(&body)
		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(body)
	})

	fmt.Println("Server at :8080")
	http.ListenAndServe(":8080", mux)
}
```

### Q116. Reading request body and query params.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
)

type CreateUser struct{ Name string `json:"name"`; Age int `json:"age"` }

func userHandler(w http.ResponseWriter, r *http.Request) {
	// Query params
	page := r.URL.Query().Get("page")
	limit := r.URL.Query().Get("limit")
	fmt.Fprintf(w, "page=%s limit=%s\n", page, limit)

	// Path value (Go 1.22+)
	// id := r.PathValue("id")

	// JSON body
	if r.Method == http.MethodPost {
		var u CreateUser
		if err := json.NewDecoder(r.Body).Decode(&u); err != nil {
			http.Error(w, err.Error(), http.StatusBadRequest)
			return
		}
		fmt.Fprintf(w, "created: %+v\n", u)
	}
}

func main() {
	http.HandleFunc("/users", userHandler)
	http.ListenAndServe(":8080", nil)
}
```

### Q117. Custom response writer for status code logging.
```go
package main

import (
	"fmt"
	"net/http"
)

type responseWriter struct {
	http.ResponseWriter
	status int
	size   int
}

func (rw *responseWriter) WriteHeader(status int) {
	rw.status = status
	rw.ResponseWriter.WriteHeader(status)
}

func (rw *responseWriter) Write(b []byte) (int, error) {
	n, err := rw.ResponseWriter.Write(b)
	rw.size += n
	return n, err
}

func loggingMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		rw := &responseWriter{ResponseWriter: w, status: 200}
		next.ServeHTTP(rw, r)
		fmt.Printf("%s %s → %d (%d bytes)\n", r.Method, r.URL.Path, rw.status, rw.size)
	})
}

func main() {
	h := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		fmt.Fprintln(w, "OK")
	})
	http.ListenAndServe(":8080", loggingMiddleware(h))
}
```

### Q118. HTTP client with headers and error handling.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type APIResponse struct {
	Origin string `json:"origin"`
	URL    string `json:"url"`
}

func apiGet(url, token string) (*APIResponse, error) {
	client := &http.Client{Timeout: 10 * time.Second}
	req, err := http.NewRequest(http.MethodGet, url, nil)
	if err != nil { return nil, err }
	req.Header.Set("Authorization", "Bearer "+token)
	req.Header.Set("Accept", "application/json")

	resp, err := client.Do(req)
	if err != nil { return nil, err }
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("unexpected status: %d", resp.StatusCode)
	}
	var result APIResponse
	json.NewDecoder(resp.Body).Decode(&result)
	return &result, nil
}

func main() {
	result, err := apiGet("https://httpbin.org/get", "my-token")
	if err != nil { fmt.Println("error:", err); return }
	fmt.Printf("%+v\n", result)
}
```

### Q119. Cookie handling.
```go
package main

import (
	"fmt"
	"net/http"
	"time"
)

func setCookieHandler(w http.ResponseWriter, r *http.Request) {
	http.SetCookie(w, &http.Cookie{
		Name:     "session",
		Value:    "abc123",
		Expires:  time.Now().Add(24 * time.Hour),
		HttpOnly: true,
		Path:     "/",
	})
	fmt.Fprintln(w, "cookie set")
}

func getCookieHandler(w http.ResponseWriter, r *http.Request) {
	cookie, err := r.Cookie("session")
	if err != nil {
		http.Error(w, "no cookie", http.StatusUnauthorized)
		return
	}
	fmt.Fprintf(w, "cookie value: %s\n", cookie.Value)
}

func main() {
	http.HandleFunc("/set", setCookieHandler)
	http.HandleFunc("/get", getCookieHandler)
	http.ListenAndServe(":8080", nil)
}
```

### Q120. HTTP server with graceful shutdown.
```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		time.Sleep(100 * time.Millisecond) // simulate work
		fmt.Fprintln(w, "OK")
	})

	srv := &http.Server{Addr: ":8080", Handler: mux}

	go func() {
		fmt.Println("Starting server...")
		if err := srv.ListenAndServe(); err != http.ErrServerClosed {
			panic(err)
		}
	}()

	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit

	fmt.Println("Shutting down gracefully...")
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	srv.Shutdown(ctx)
	fmt.Println("Server stopped")
}
```

### Q121. HTTP file server.
```go
package main

import (
	"fmt"
	"net/http"
)

func main() {
	// Serve static files from ./static directory
	fs := http.FileServer(http.Dir("./static"))
	http.Handle("/static/", http.StripPrefix("/static/", fs))

	// Or serve a single file
	http.HandleFunc("/favicon.ico", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "./static/favicon.ico")
	})

	fmt.Println("File server at :8080")
	http.ListenAndServe(":8080", nil)
}
```

### Q122. Retrying HTTP requests with exponential backoff.
```go
package main

import (
	"fmt"
	"math"
	"net/http"
	"time"
)

func fetchWithRetry(url string, maxRetries int) (*http.Response, error) {
	client := &http.Client{Timeout: 5 * time.Second}
	var lastErr error
	for i := 0; i < maxRetries; i++ {
		if i > 0 {
			wait := time.Duration(math.Pow(2, float64(i))) * 100 * time.Millisecond
			fmt.Printf("retry %d, waiting %v\n", i, wait)
			time.Sleep(wait)
		}
		resp, err := client.Get(url)
		if err == nil && resp.StatusCode < 500 { return resp, nil }
		if err != nil { lastErr = err } else { lastErr = fmt.Errorf("status %d", resp.StatusCode) }
	}
	return nil, fmt.Errorf("after %d retries: %w", maxRetries, lastErr)
}

func main() {
	resp, err := fetchWithRetry("https://httpbin.org/status/200", 3)
	if err != nil { fmt.Println("error:", err); return }
	defer resp.Body.Close()
	fmt.Println("status:", resp.Status)
}
```

### Q123. `net/http/httptest` for testing handlers.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
	"testing"
)

func healthHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
}

func TestHealthHandler(t *testing.T) {
	req := httptest.NewRequest(http.MethodGet, "/health", nil)
	rr := httptest.NewRecorder()

	healthHandler(rr, req)

	if rr.Code != http.StatusOK {
		t.Errorf("expected 200, got %d", rr.Code)
	}
	var body map[string]string
	json.NewDecoder(rr.Body).Decode(&body)
	if body["status"] != "ok" {
		t.Errorf("unexpected body: %v", body)
	}
	fmt.Println("handler test passed")
}

func main() { fmt.Println("Run: go test ./...") }
```

---

## TOPIC 19: `encoding` Packages (Q124–Q129)

### Q124. JSON streaming — encoder/decoder vs marshal/unmarshal.
```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
)

type Product struct {
	ID    int     `json:"id"`
	Name  string  `json:"name"`
	Price float64 `json:"price"`
}

func main() {
	products := []Product{
		{1, "Apple", 1.99},
		{2, "Banana", 0.99},
		{3, "Cherry", 3.49},
	}

	// Streaming encode (efficient for large data)
	var buf bytes.Buffer
	enc := json.NewEncoder(&buf)
	enc.SetIndent("", "  ")
	enc.Encode(products)
	fmt.Println(buf.String())

	// Streaming decode
	dec := json.NewDecoder(&buf)
	var decoded []Product
	dec.Decode(&decoded)
	for _, p := range decoded {
		fmt.Printf("$%.2f - %s\n", p.Price, p.Name)
	}
}
```

### Q125. `encoding/xml` — marshal and unmarshal.
```go
package main

import (
	"encoding/xml"
	"fmt"
)

type Book struct {
	XMLName xml.Name `xml:"book"`
	Title   string   `xml:"title"`
	Author  string   `xml:"author"`
	Year    int      `xml:"year"`
}

func main() {
	b := Book{Title: "The Go Programming Language", Author: "Donovan & Kernighan", Year: 2015}
	data, _ := xml.MarshalIndent(b, "", "  ")
	fmt.Println(string(data))

	xmlStr := `<book><title>Go in Action</title><author>Kennedy</author><year>2015</year></book>`
	var b2 Book
	xml.Unmarshal([]byte(xmlStr), &b2)
	fmt.Printf("%+v\n", b2)
}
```

### Q126. `encoding/gob` — binary serialization.
```go
package main

import (
	"bytes"
	"encoding/gob"
	"fmt"
)

type Employee struct {
	Name   string
	Salary float64
	Skills []string
}

func main() {
	emp := Employee{"Alice", 95000.0, []string{"Go", "Kubernetes", "SQL"}}

	// Encode
	var buf bytes.Buffer
	enc := gob.NewEncoder(&buf)
	enc.Encode(emp)
	fmt.Printf("encoded: %d bytes\n", buf.Len())

	// Decode
	var decoded Employee
	dec := gob.NewDecoder(&buf)
	dec.Decode(&decoded)
	fmt.Printf("decoded: %+v\n", decoded)
}
```

### Q127. `encoding/base64`.
```go
package main

import (
	"encoding/base64"
	"fmt"
)

func main() {
	data := "Hello, Go! Binary: \x00\x01\x02"

	// Standard encoding
	encoded := base64.StdEncoding.EncodeToString([]byte(data))
	fmt.Println("encoded:", encoded)

	decoded, err := base64.StdEncoding.DecodeString(encoded)
	if err != nil { panic(err) }
	fmt.Printf("decoded: %q\n", string(decoded))

	// URL-safe encoding (for URLs/filenames)
	urlEncoded := base64.URLEncoding.EncodeToString([]byte("user:password"))
	fmt.Println("url-safe:", urlEncoded)
}
```

### Q128. `encoding/csv` with custom delimiter.
```go
package main

import (
	"encoding/csv"
	"fmt"
	"strings"
)

func main() {
	tsvData := "name\tage\tcity\nAlice\t25\tNYC\nBob\t30\tLA"

	r := csv.NewReader(strings.NewReader(tsvData))
	r.Comma = '\t'

	records, err := r.ReadAll()
	if err != nil { panic(err) }

	header := records[0]
	for _, row := range records[1:] {
		for i, val := range row {
			fmt.Printf("%s: %s  ", header[i], val)
		}
		fmt.Println()
	}
}
```

### Q129. `encoding/hex` and checksums.
```go
package main

import (
	"crypto/md5"
	"crypto/sha256"
	"encoding/hex"
	"fmt"
)

func main() {
	data := []byte("Hello, Go!")

	// Hex encode/decode
	encoded := hex.EncodeToString(data)
	fmt.Println("hex:", encoded)
	decoded, _ := hex.DecodeString(encoded)
	fmt.Println("decoded:", string(decoded))

	// SHA256 checksum
	h := sha256.Sum256(data)
	fmt.Println("sha256:", hex.EncodeToString(h[:]))

	// MD5 (not for security — use for checksums/dedup)
	m := md5.Sum(data)
	fmt.Println("md5:", hex.EncodeToString(m[:]))
}
```

---

## TOPIC 20: `sync` Package Deep Dive (Q130–Q135)

### Q130. `sync.Map` — concurrent-safe map.
```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var m sync.Map

	// Store
	m.Store("alice", 90)
	m.Store("bob", 85)

	// Load
	if v, ok := m.Load("alice"); ok {
		fmt.Println("alice:", v)
	}

	// LoadOrStore
	actual, loaded := m.LoadOrStore("charlie", 75)
	fmt.Println("charlie:", actual, "existed:", loaded)

	// Range
	m.Range(func(k, v interface{}) bool {
		fmt.Printf("%v: %v\n", k, v)
		return true // continue iteration
	})

	// Delete
	m.Delete("bob")
}
```

### Q131. `sync.Cond` — conditional variable.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Queue struct {
	mu    sync.Mutex
	cond  *sync.Cond
	items []int
}

func NewQueue() *Queue {
	q := &Queue{}
	q.cond = sync.NewCond(&q.mu)
	return q
}

func (q *Queue) Push(v int) {
	q.mu.Lock()
	q.items = append(q.items, v)
	q.cond.Signal() // wake one waiting goroutine
	q.mu.Unlock()
}

func (q *Queue) Pop() int {
	q.mu.Lock()
	defer q.mu.Unlock()
	for len(q.items) == 0 { q.cond.Wait() } // release lock and wait
	v := q.items[0]
	q.items = q.items[1:]
	return v
}

func main() {
	q := NewQueue()
	go func() { time.Sleep(100 * time.Millisecond); q.Push(42) }()
	fmt.Println("got:", q.Pop())
}
```

### Q132. Semaphore using buffered channel.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Semaphore chan struct{}

func NewSemaphore(n int) Semaphore { return make(Semaphore, n) }
func (s Semaphore) Acquire()       { s <- struct{}{} }
func (s Semaphore) Release()       { <-s }

func main() {
	sem := NewSemaphore(3) // max 3 concurrent
	var wg sync.WaitGroup

	for i := 1; i <= 8; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			sem.Acquire()
			defer sem.Release()
			fmt.Printf("worker %d running\n", id)
			time.Sleep(100 * time.Millisecond)
			fmt.Printf("worker %d done\n", id)
		}(i)
	}
	wg.Wait()
}
```

### Q133. Read-write lock pattern for config reloading.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Config struct {
	mu      sync.RWMutex
	values  map[string]string
	version int
}

func (c *Config) Get(key string) string {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.values[key]
}

func (c *Config) Reload(newValues map[string]string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.values = newValues
	c.version++
	fmt.Println("config reloaded, version:", c.version)
}

func main() {
	cfg := &Config{values: map[string]string{"host": "localhost", "port": "8080"}}

	// Many concurrent readers
	var wg sync.WaitGroup
	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			fmt.Println("host:", cfg.Get("host"))
		}()
	}

	// Reload from another goroutine
	go func() {
		time.Sleep(50 * time.Millisecond)
		cfg.Reload(map[string]string{"host": "production.example.com", "port": "443"})
	}()

	wg.Wait()
	time.Sleep(100 * time.Millisecond)
	fmt.Println("final host:", cfg.Get("host"))
}
```

### Q134. Goroutine leak detection pattern.
```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

// Always pass context to allow cancellation — prevents goroutine leaks
func processItems(ctx context.Context, items []int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for _, item := range items {
			select {
			case <-ctx.Done():
				fmt.Println("goroutine exiting due to cancellation")
				return
			case out <- item * 2:
			}
		}
	}()
	return out
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()

	items := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
	ch := processItems(ctx, items)

	var wg sync.WaitGroup
	wg.Add(1)
	go func() {
		defer wg.Done()
		for v := range ch { fmt.Println(v) }
	}()
	wg.Wait()
}
```

### Q135. `errgroup` for concurrent error handling.
```go
package main

import (
	"context"
	"fmt"
	"time"

	"golang.org/x/sync/errgroup"
)

func fetchResource(ctx context.Context, name string, delay time.Duration) error {
	select {
	case <-ctx.Done(): return ctx.Err()
	case <-time.After(delay):
		fmt.Printf("fetched %s\n", name)
		return nil
	}
}

func main() {
	g, ctx := errgroup.WithContext(context.Background())

	resources := []struct{ name string; delay time.Duration }{
		{"users", 100 * time.Millisecond},
		{"products", 150 * time.Millisecond},
		{"orders", 200 * time.Millisecond},
	}

	for _, r := range resources {
		r := r // capture
		g.Go(func() error { return fetchResource(ctx, r.name, r.delay) })
	}

	if err := g.Wait(); err != nil {
		fmt.Println("error:", err)
	} else {
		fmt.Println("all resources fetched")
	}
}
// go get golang.org/x/sync/errgroup
```

---

## TOPIC 21: `os`, `path/filepath`, `flag` (Q136–Q141)

### Q136. `flag` package — CLI flags.
```go
package main

import (
	"flag"
	"fmt"
)

func main() {
	host := flag.String("host", "localhost", "server host")
	port := flag.Int("port", 8080, "server port")
	verbose := flag.Bool("verbose", false, "enable verbose logging")
	flag.Parse()

	fmt.Printf("host=%s port=%d verbose=%v\n", *host, *port, *verbose)
	fmt.Printf("remaining args: %v\n", flag.Args())
}
// Run: go run main.go -host=example.com -port=9090 -verbose
```

### Q137. `filepath` — cross-platform path operations.
```go
package main

import (
	"fmt"
	"path/filepath"
)

func main() {
	// Join paths
	p := filepath.Join("home", "user", "documents", "file.txt")
	fmt.Println(p)

	fmt.Println(filepath.Dir(p))
	fmt.Println(filepath.Base(p))
	fmt.Println(filepath.Ext(p))

	// Absolute path
	abs, _ := filepath.Abs("./relative/path")
	fmt.Println(abs)

	// Walk directory tree
	filepath.Walk(".", func(path string, info interface{ Name() string }, err error) error {
		fmt.Println(path)
		return nil
	})
}
```

### Q138. Walk directory and filter by extension.
```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
)

func findByExt(root, ext string) ([]string, error) {
	var files []string
	err := filepath.WalkDir(root, func(path string, d os.DirEntry, err error) error {
		if err != nil { return err }
		if !d.IsDir() && filepath.Ext(path) == ext {
			files = append(files, path)
		}
		return nil
	})
	return files, err
}

func main() {
	goFiles, err := findByExt(".", ".go")
	if err != nil { panic(err) }
	for _, f := range goFiles {
		fmt.Println(f)
	}
}
```

### Q139. Temp files and temp directories.
```go
package main

import (
	"fmt"
	"os"
)

func main() {
	// Temp file
	f, err := os.CreateTemp("", "myapp-*.txt")
	if err != nil { panic(err) }
	defer os.Remove(f.Name())

	f.WriteString("temporary content")
	f.Close()
	fmt.Println("temp file:", f.Name())

	data, _ := os.ReadFile(f.Name())
	fmt.Println(string(data))

	// Temp directory
	dir, _ := os.MkdirTemp("", "myapp-*")
	defer os.RemoveAll(dir)
	fmt.Println("temp dir:", dir)

	// Create file inside temp dir
	os.WriteFile(dir+"/config.json", []byte(`{"debug":true}`), 0644)
}
```

### Q140. Watch for file changes using polling.
```go
package main

import (
	"context"
	"fmt"
	"os"
	"time"
)

func watchFile(ctx context.Context, path string, onChange func()) error {
	var lastMod time.Time
	ticker := time.NewTicker(500 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done(): return ctx.Err()
		case <-ticker.C:
			info, err := os.Stat(path)
			if err != nil { continue }
			if !lastMod.IsZero() && info.ModTime().After(lastMod) {
				onChange()
			}
			lastMod = info.ModTime()
		}
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	// Create a test file
	os.WriteFile("watched.txt", []byte("initial"), 0644)
	defer os.Remove("watched.txt")

	go func() {
		time.Sleep(1 * time.Second)
		os.WriteFile("watched.txt", []byte("modified"), 0644)
	}()

	watchFile(ctx, "watched.txt", func() { fmt.Println("file changed!") })
}
```

### Q141. Process management with `os/exec`.
```go
package main

import (
	"bytes"
	"fmt"
	"os/exec"
	"strings"
)

func main() {
	// Simple command
	out, err := exec.Command("echo", "Hello from exec").Output()
	if err != nil { panic(err) }
	fmt.Print(string(out))

	// Command with stdin
	cmd := exec.Command("grep", "Go")
	cmd.Stdin = strings.NewReader("Hello Go\nHello World\nGo is great")
	var stdout bytes.Buffer
	cmd.Stdout = &stdout
	cmd.Run()
	fmt.Println(stdout.String())

	// Check if command exists
	if _, err := exec.LookPath("git"); err == nil {
		out, _ := exec.Command("git", "--version").Output()
		fmt.Print(string(out))
	}
}
```

---

## TOPIC 22: `database/sql` (Q142–Q147)

### Q142. Connect, ping, and basic CRUD with SQLite.
```go
package main

import (
	"database/sql"
	"fmt"
	"log"

	_ "github.com/mattn/go-sqlite3" // driver import
)

func main() {
	db, err := sql.Open("sqlite3", ":memory:")
	if err != nil { log.Fatal(err) }
	defer db.Close()

	if err := db.Ping(); err != nil { log.Fatal(err) }

	// Create table
	db.Exec(`CREATE TABLE users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, age INTEGER)`)

	// Insert
	result, _ := db.Exec("INSERT INTO users (name, age) VALUES (?, ?)", "Alice", 25)
	id, _ := result.LastInsertId()
	fmt.Println("inserted id:", id)

	// Query single row
	var name string
	var age int
	db.QueryRow("SELECT name, age FROM users WHERE id = ?", id).Scan(&name, &age)
	fmt.Printf("user: %s, age: %d\n", name, age)

	// Query multiple rows
	rows, _ := db.Query("SELECT name, age FROM users")
	defer rows.Close()
	for rows.Next() {
		rows.Scan(&name, &age)
		fmt.Printf("  - %s (%d)\n", name, age)
	}
}
```

### Q143. Prepared statements and transactions.
```go
package main

import (
	"database/sql"
	"fmt"
	"log"

	_ "github.com/mattn/go-sqlite3"
)

func transferFunds(db *sql.DB, fromID, toID int, amount float64) error {
	tx, err := db.Begin()
	if err != nil { return err }
	defer tx.Rollback() // no-op if committed

	_, err = tx.Exec("UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, fromID)
	if err != nil { return err }

	_, err = tx.Exec("UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, toID)
	if err != nil { return err }

	return tx.Commit()
}

func main() {
	db, _ := sql.Open("sqlite3", ":memory:")
	defer db.Close()

	db.Exec(`CREATE TABLE accounts (id INTEGER PRIMARY KEY, balance REAL)`)
	db.Exec("INSERT INTO accounts VALUES (1, 1000.0), (2, 500.0)")

	// Prepared statement for repeated inserts
	stmt, _ := db.Prepare("INSERT INTO accounts (balance) VALUES (?)")
	defer stmt.Close()
	for _, balance := range []float64{100, 200, 300} {
		stmt.Exec(balance)
	}

	if err := transferFunds(db, 1, 2, 250.0); err != nil {
		log.Println("transfer failed:", err)
	} else {
		fmt.Println("transfer successful")
	}
}
```

### Q144. Connection pool configuration.
```go
package main

import (
	"database/sql"
	"fmt"
	"time"

	_ "github.com/mattn/go-sqlite3"
)

func main() {
	db, _ := sql.Open("sqlite3", "app.db")
	defer db.Close()

	// Configure connection pool
	db.SetMaxOpenConns(25)              // max open connections
	db.SetMaxIdleConns(10)              // max idle connections
	db.SetConnMaxLifetime(5 * time.Minute) // max connection lifetime
	db.SetConnMaxIdleTime(3 * time.Minute) // max idle time

	// Pool stats
	stats := db.Stats()
	fmt.Printf("Open: %d, Idle: %d, InUse: %d\n",
		stats.OpenConnections, stats.Idle, stats.InUse)
}
```

### Q145. Repository pattern with `database/sql`.
```go
package main

import (
	"context"
	"database/sql"
	"fmt"

	_ "github.com/mattn/go-sqlite3"
)

type User struct{ ID int64; Name string; Email string }

type UserRepository struct{ db *sql.DB }

func (r *UserRepository) Create(ctx context.Context, u User) (int64, error) {
	result, err := r.db.ExecContext(ctx, "INSERT INTO users (name, email) VALUES (?, ?)", u.Name, u.Email)
	if err != nil { return 0, err }
	return result.LastInsertId()
}

func (r *UserRepository) FindByID(ctx context.Context, id int64) (*User, error) {
	u := &User{}
	err := r.db.QueryRowContext(ctx, "SELECT id, name, email FROM users WHERE id = ?", id).Scan(&u.ID, &u.Name, &u.Email)
	if err == sql.ErrNoRows { return nil, nil }
	return u, err
}

func main() {
	db, _ := sql.Open("sqlite3", ":memory:")
	db.Exec("CREATE TABLE users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, email TEXT)")

	repo := &UserRepository{db: db}
	ctx := context.Background()

	id, _ := repo.Create(ctx, User{Name: "Alice", Email: "alice@example.com"})
	u, _ := repo.FindByID(ctx, id)
	fmt.Printf("%+v\n", u)
}
```

### Q146. Query with `sql.NullString` for nullable fields.
```go
package main

import (
	"database/sql"
	"fmt"

	_ "github.com/mattn/go-sqlite3"
)

type Profile struct {
	ID       int64
	Name     string
	Bio      sql.NullString // nullable
	Website  sql.NullString // nullable
}

func main() {
	db, _ := sql.Open("sqlite3", ":memory:")
	db.Exec("CREATE TABLE profiles (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, bio TEXT, website TEXT)")

	db.Exec("INSERT INTO profiles (name, bio, website) VALUES (?, ?, ?)", "Alice", "Developer", nil)
	db.Exec("INSERT INTO profiles (name, bio, website) VALUES (?, ?, ?)", "Bob", nil, "https://bob.dev")

	rows, _ := db.Query("SELECT id, name, bio, website FROM profiles")
	defer rows.Close()

	for rows.Next() {
		var p Profile
		rows.Scan(&p.ID, &p.Name, &p.Bio, &p.Website)
		bio := "N/A"
		if p.Bio.Valid { bio = p.Bio.String }
		fmt.Printf("[%d] %s bio=%s\n", p.ID, p.Name, bio)
	}
}
```

### Q147. Bulk insert with transaction.
```go
package main

import (
	"database/sql"
	"fmt"
	"time"

	_ "github.com/mattn/go-sqlite3"
)

func bulkInsert(db *sql.DB, records [][]interface{}) error {
	tx, err := db.Begin()
	if err != nil { return err }
	defer tx.Rollback()

	stmt, err := tx.Prepare("INSERT INTO logs (level, message, created_at) VALUES (?, ?, ?)")
	if err != nil { return err }
	defer stmt.Close()

	for _, r := range records {
		if _, err := stmt.Exec(r...); err != nil { return err }
	}
	return tx.Commit()
}

func main() {
	db, _ := sql.Open("sqlite3", ":memory:")
	db.Exec("CREATE TABLE logs (id INTEGER PRIMARY KEY AUTOINCREMENT, level TEXT, message TEXT, created_at TEXT)")

	records := [][]interface{}{
		{"INFO", "server started", time.Now().Format(time.RFC3339)},
		{"WARN", "high memory usage", time.Now().Format(time.RFC3339)},
		{"ERROR", "connection timeout", time.Now().Format(time.RFC3339)},
	}

	start := time.Now()
	bulkInsert(db, records)
	fmt.Printf("inserted %d records in %v\n", len(records), time.Since(start))
}
```

---

## TOPIC 23: `crypto` and Security (Q148–Q152)

### Q148. Hashing passwords with bcrypt.
```go
package main

import (
	"fmt"

	"golang.org/x/crypto/bcrypt"
)

func hashPassword(password string) (string, error) {
	bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
	return string(bytes), err
}

func checkPassword(password, hash string) bool {
	return bcrypt.CompareHashAndPassword([]byte(hash), []byte(password)) == nil
}

func main() {
	hash, _ := hashPassword("my-secret-password")
	fmt.Println("hash:", hash)

	fmt.Println("correct:", checkPassword("my-secret-password", hash))
	fmt.Println("wrong:", checkPassword("wrong-password", hash))
}
// go get golang.org/x/crypto/bcrypt
```

### Q149. AES encryption and decryption.
```go
package main

import (
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"encoding/hex"
	"fmt"
	"io"
)

func encrypt(plaintext, key []byte) (string, error) {
	block, err := aes.NewCipher(key)
	if err != nil { return "", err }

	ciphertext := make([]byte, aes.BlockSize+len(plaintext))
	iv := ciphertext[:aes.BlockSize]
	io.ReadFull(rand.Reader, iv)

	stream := cipher.NewCFBEncrypter(block, iv)
	stream.XORKeyStream(ciphertext[aes.BlockSize:], plaintext)
	return hex.EncodeToString(ciphertext), nil
}

func decrypt(ciphertextHex string, key []byte) (string, error) {
	ciphertext, _ := hex.DecodeString(ciphertextHex)
	block, err := aes.NewCipher(key)
	if err != nil { return "", err }

	iv := ciphertext[:aes.BlockSize]
	ciphertext = ciphertext[aes.BlockSize:]

	stream := cipher.NewCFBDecrypter(block, iv)
	stream.XORKeyStream(ciphertext, ciphertext)
	return string(ciphertext), nil
}

func main() {
	key := make([]byte, 32) // AES-256
	rand.Read(key)

	encrypted, _ := encrypt([]byte("secret message"), key)
	fmt.Println("encrypted:", encrypted)

	decrypted, _ := decrypt(encrypted, key)
	fmt.Println("decrypted:", decrypted)
}
```

### Q150. Generate random tokens and UUIDs.
```go
package main

import (
	"crypto/rand"
	"encoding/hex"
	"fmt"
)

func generateToken(n int) string {
	bytes := make([]byte, n)
	rand.Read(bytes)
	return hex.EncodeToString(bytes)
}

func generateUUID() string {
	uuid := make([]byte, 16)
	rand.Read(uuid)
	uuid[6] = (uuid[6] & 0x0f) | 0x40 // version 4
	uuid[8] = (uuid[8] & 0x3f) | 0x80 // variant bits
	return fmt.Sprintf("%08x-%04x-%04x-%04x-%012x",
		uuid[0:4], uuid[4:6], uuid[6:8], uuid[8:10], uuid[10:])
}

func main() {
	fmt.Println("token:", generateToken(32))
	fmt.Println("uuid:", generateUUID())
}
```

### Q151. HMAC for request signing.
```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"fmt"
)

func sign(message, key []byte) string {
	mac := hmac.New(sha256.New, key)
	mac.Write(message)
	return hex.EncodeToString(mac.Sum(nil))
}

func verify(message, key []byte, signature string) bool {
	expected := sign(message, key)
	return hmac.Equal([]byte(expected), []byte(signature))
}

func main() {
	key := []byte("super-secret-key")
	message := []byte(`{"user_id":42,"action":"delete"}`)

	sig := sign(message, key)
	fmt.Println("signature:", sig)
	fmt.Println("valid:", verify(message, key, sig))
	fmt.Println("tampered:", verify([]byte(`{"user_id":99}`), key, sig))
}
```

### Q152. TLS configuration for HTTP server.
```go
package main

import (
	"crypto/tls"
	"fmt"
	"net/http"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Secure connection: %v\n", r.TLS != nil)
	})

	tlsConfig := &tls.Config{
		MinVersion: tls.VersionTLS13,
		CipherSuites: []uint16{
			tls.TLS_AES_256_GCM_SHA384,
			tls.TLS_CHACHA20_POLY1305_SHA256,
		},
	}

	server := &http.Server{
		Addr:      ":8443",
		Handler:   mux,
		TLSConfig: tlsConfig,
	}

	fmt.Println("HTTPS server at :8443")
	// server.ListenAndServeTLS("cert.pem", "key.pem")
	_ = server
}
```

---

## TOPIC 24: `log` and Structured Logging (Q153–Q157)

### Q153. Standard `log` package.
```go
package main

import (
	"log"
	"os"
)

func main() {
	// Default logger
	log.Println("default log")
	log.Printf("formatted: %d\n", 42)

	// Custom logger
	infoLog := log.New(os.Stdout, "INFO: ", log.Ldate|log.Ltime|log.Lshortfile)
	errLog := log.New(os.Stderr, "ERROR: ", log.Ldate|log.Ltime|log.Llongfile)

	infoLog.Println("server started")
	errLog.Println("connection failed")

	// Log to file
	f, _ := os.Create("app.log")
	defer f.Close()
	fileLog := log.New(f, "", log.LstdFlags)
	fileLog.Println("logged to file")
}
```

### Q154. Structured logging with `log/slog` (Go 1.21+).
```go
package main

import (
	"context"
	"log/slog"
	"os"
)

func main() {
	// JSON handler for production
	logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelDebug,
	}))
	slog.SetDefault(logger)

	slog.Info("server started", "port", 8080, "env", "production")
	slog.Debug("debug info", "key", "value")
	slog.Warn("high memory", "usage_percent", 85)
	slog.Error("connection failed", "host", "db.example.com", "error", "timeout")

	// With context and attributes
	ctx := context.Background()
	logger.InfoContext(ctx, "request processed",
		slog.String("method", "GET"),
		slog.String("path", "/api/users"),
		slog.Int("status", 200),
		slog.Float64("duration_ms", 12.5),
	)

	// Logger with pre-set fields
	reqLogger := logger.With("request_id", "req-abc-123", "user_id", 42)
	reqLogger.Info("user action", "action", "login")
}
```

### Q155. Log levels and filtering.
```go
package main

import (
	"log/slog"
	"os"
)

type LevelFilter struct {
	handler slog.Handler
	level   slog.Level
}

func (f *LevelFilter) Enabled(ctx interface{ Deadline() (interface{}, bool) }, level slog.Level) bool {
	return level >= f.level
}

func main() {
	// Text handler for development
	textLogger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelWarn, // only warn and above
	}))

	textLogger.Debug("this is hidden")
	textLogger.Info("this is also hidden")
	textLogger.Warn("this is shown")
	textLogger.Error("this is shown too")
}
```

### Q156. Request logging middleware.
```go
package main

import (
	"log/slog"
	"net/http"
	"os"
	"time"
)

func requestLogger(logger *slog.Logger) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := time.Now()
			next.ServeHTTP(w, r)
			logger.Info("request",
				"method", r.Method,
				"path", r.URL.Path,
				"duration", time.Since(start),
				"remote_addr", r.RemoteAddr,
			)
		})
	}
}

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { w.Write([]byte("ok")) })
	http.ListenAndServe(":8080", requestLogger(logger)(mux))
}
```

### Q157. Rotating log files.
```go
package main

import (
	"fmt"
	"log"
	"os"
	"time"
)

type RotatingLogger struct {
	dir      string
	logger   *log.Logger
	file     *os.File
	openedAt time.Time
	maxAge   time.Duration
}

func NewRotatingLogger(dir string, maxAge time.Duration) (*RotatingLogger, error) {
	rl := &RotatingLogger{dir: dir, maxAge: maxAge}
	return rl, rl.rotate()
}

func (rl *RotatingLogger) rotate() error {
	if rl.file != nil { rl.file.Close() }
	name := fmt.Sprintf("%s/app-%s.log", rl.dir, time.Now().Format("2006-01-02-15"))
	f, err := os.OpenFile(name, os.O_CREATE|os.O_APPEND|os.O_WRONLY, 0644)
	if err != nil { return err }
	rl.file = f
	rl.logger = log.New(f, "", log.LstdFlags)
	rl.openedAt = time.Now()
	return nil
}

func (rl *RotatingLogger) Log(msg string) {
	if time.Since(rl.openedAt) > rl.maxAge { rl.rotate() }
	rl.logger.Println(msg)
}

func main() {
	os.MkdirAll("logs", 0755)
	rl, _ := NewRotatingLogger("logs", time.Hour)
	rl.Log("application started")
	rl.Log("processing request")
	fmt.Println("logs written")
	os.RemoveAll("logs")
}
```

---

## TOPIC 25: `math`, `rand`, `sort`, `heap` (Q158–Q165)

### Q158. `math` package — common functions.
```go
package main

import (
	"fmt"
	"math"
)

func main() {
	fmt.Printf("Pi=%.5f E=%.5f\n", math.Pi, math.E)
	fmt.Println(math.Abs(-3.14))
	fmt.Println(math.Sqrt(144))
	fmt.Println(math.Pow(2, 10))
	fmt.Println(math.Log(math.E))    // natural log
	fmt.Println(math.Log2(1024))
	fmt.Println(math.Log10(1000))
	fmt.Println(math.Floor(3.7), math.Ceil(3.2), math.Round(3.5))
	fmt.Println(math.Max(3.0, 5.0), math.Min(3.0, 5.0))
	fmt.Println(math.IsNaN(math.NaN()), math.IsInf(math.Inf(1), 1))
}
```

### Q159. Random number generation.
```go
package main

import (
	"fmt"
	"math/rand"
	"time"
)

func main() {
	// Seeded random (Go 1.20+ auto-seeds)
	rng := rand.New(rand.NewSource(time.Now().UnixNano()))

	// Random int in range [0, n)
	fmt.Println(rng.Intn(100))

	// Random float in [0.0, 1.0)
	fmt.Printf("%.4f\n", rng.Float64())

	// Shuffle slice
	s := []int{1, 2, 3, 4, 5}
	rng.Shuffle(len(s), func(i, j int) { s[i], s[j] = s[j], s[i] })
	fmt.Println(s)

	// Random element
	items := []string{"apple", "banana", "cherry", "date"}
	fmt.Println(items[rng.Intn(len(items))])

	// Normal distribution
	mean, stddev := 170.0, 10.0
	height := rng.NormFloat64()*stddev + mean
	fmt.Printf("height: %.1f cm\n", height)
}
```

### Q160. Priority queue using `container/heap`.
```go
package main

import (
	"container/heap"
	"fmt"
)

type Item struct{ value string; priority int; index int }
type PriorityQueue []*Item

func (pq PriorityQueue) Len() int            { return len(pq) }
func (pq PriorityQueue) Less(i, j int) bool { return pq[i].priority > pq[j].priority } // max-heap
func (pq PriorityQueue) Swap(i, j int)      { pq[i], pq[j] = pq[j], pq[i]; pq[i].index = i; pq[j].index = j }
func (pq *PriorityQueue) Push(x interface{}) { item := x.(*Item); item.index = len(*pq); *pq = append(*pq, item) }
func (pq *PriorityQueue) Pop() interface{} {
	old := *pq; n := len(old); item := old[n-1]; *pq = old[:n-1]; return item
}

func main() {
	pq := &PriorityQueue{}
	heap.Init(pq)
	heap.Push(pq, &Item{"low priority task", 1, 0})
	heap.Push(pq, &Item{"high priority task", 10, 0})
	heap.Push(pq, &Item{"medium priority task", 5, 0})

	for pq.Len() > 0 {
		item := heap.Pop(pq).(*Item)
		fmt.Printf("[%d] %s\n", item.priority, item.value)
	}
}
```

### Q161. `container/list` — doubly linked list.
```go
package main

import (
	"container/list"
	"fmt"
)

func main() {
	l := list.New()
	l.PushBack("a")
	l.PushBack("b")
	l.PushBack("c")
	l.PushFront("z")

	for e := l.Front(); e != nil; e = e.Next() {
		fmt.Print(e.Value, " ")
	}
	fmt.Println()

	// Remove middle element
	for e := l.Front(); e != nil; e = e.Next() {
		if e.Value == "b" { l.Remove(e); break }
	}

	for e := l.Front(); e != nil; e = e.Next() {
		fmt.Print(e.Value, " ")
	}
	fmt.Println()
}
```

### Q162. Custom sort with `sort.Interface`.
```go
package main

import (
	"fmt"
	"sort"
)

type ByMultiple []struct{ Name string; Age int; Score float64 }

func (b ByMultiple) Len() int      { return len(b) }
func (b ByMultiple) Swap(i, j int) { b[i], b[j] = b[j], b[i] }
func (b ByMultiple) Less(i, j int) bool {
	if b[i].Score != b[j].Score { return b[i].Score > b[j].Score }
	if b[i].Age != b[j].Age { return b[i].Age < b[j].Age }
	return b[i].Name < b[j].Name
}

func main() {
	students := ByMultiple{
		{"Alice", 20, 95.5},
		{"Bob", 22, 95.5},
		{"Charlie", 21, 88.0},
		{"Diana", 20, 95.5},
	}
	sort.Sort(students)
	for _, s := range students {
		fmt.Printf("%s (age=%d, score=%.1f)\n", s.Name, s.Age, s.Score)
	}
}
```

### Q163. `math/big` for arbitrary precision.
```go
package main

import (
	"fmt"
	"math/big"
)

func factorial(n int64) *big.Int {
	result := big.NewInt(1)
	for i := int64(2); i <= n; i++ {
		result.Mul(result, big.NewInt(i))
	}
	return result
}

func main() {
	fmt.Println(factorial(50))
	fmt.Println(factorial(100))

	// Big float
	pi := new(big.Float).SetPrec(200).SetString("3.14159265358979323846264338327950288419716939937510")
	fmt.Printf("%.50f\n", pi)
}
```

### Q164. Statistics functions.
```go
package main

import (
	"fmt"
	"math"
	"sort"
)

func mean(data []float64) float64 {
	sum := 0.0
	for _, v := range data { sum += v }
	return sum / float64(len(data))
}

func median(data []float64) float64 {
	sorted := make([]float64, len(data))
	copy(sorted, data)
	sort.Float64s(sorted)
	n := len(sorted)
	if n%2 == 0 { return (sorted[n/2-1] + sorted[n/2]) / 2 }
	return sorted[n/2]
}

func stddev(data []float64) float64 {
	m := mean(data)
	sum := 0.0
	for _, v := range data { sum += (v - m) * (v - m) }
	return math.Sqrt(sum / float64(len(data)))
}

func main() {
	data := []float64{2, 4, 4, 4, 5, 5, 7, 9}
	fmt.Printf("Mean:   %.2f\n", mean(data))
	fmt.Printf("Median: %.2f\n", median(data))
	fmt.Printf("StdDev: %.2f\n", stddev(data))
}
```

### Q165. `math/rand/v2` — new API (Go 1.22+).
```go
package main

import (
	"fmt"
	"math/rand/v2"
)

func main() {
	// No explicit seeding needed in v2
	fmt.Println(rand.IntN(100))
	fmt.Println(rand.Float64())

	// Weighted random selection
	weights := []float64{10, 30, 60} // probabilities summing to 100
	total := 0.0
	for _, w := range weights { total += w }

	r := rand.Float64() * total
	cumulative := 0.0
	for i, w := range weights {
		cumulative += w
		if r <= cumulative {
			fmt.Printf("selected item %d (weight=%.0f%%)\n", i, w)
			break
		}
	}
}
```

---

## TOPIC 26–27: Advanced Concurrency Patterns (Q166–Q180)

### Q166. Bounded goroutine pool.
```go
package main

import (
	"fmt"
	"sync"
)

type Pool struct {
	sem chan struct{}
	wg  sync.WaitGroup
}

func NewPool(size int) *Pool { return &Pool{sem: make(chan struct{}, size)} }

func (p *Pool) Submit(f func()) {
	p.sem <- struct{}{}
	p.wg.Add(1)
	go func() {
		defer func() { <-p.sem; p.wg.Done() }()
		f()
	}()
}

func (p *Pool) Wait() { p.wg.Wait() }

func main() {
	pool := NewPool(3)
	for i := 0; i < 10; i++ {
		i := i
		pool.Submit(func() { fmt.Printf("task %d\n", i) })
	}
	pool.Wait()
}
```

### Q167. Publish-subscribe pattern.
```go
package main

import (
	"fmt"
	"sync"
)

type Event struct{ Type string; Data interface{} }
type Handler func(Event)

type EventBus struct {
	mu       sync.RWMutex
	handlers map[string][]Handler
}

func (b *EventBus) Subscribe(eventType string, h Handler) {
	b.mu.Lock()
	defer b.mu.Unlock()
	b.handlers[eventType] = append(b.handlers[eventType], h)
}

func (b *EventBus) Publish(e Event) {
	b.mu.RLock()
	defer b.mu.RUnlock()
	for _, h := range b.handlers[e.Type] { go h(e) }
}

func main() {
	bus := &EventBus{handlers: make(map[string][]Handler)}
	var wg sync.WaitGroup

	wg.Add(2)
	bus.Subscribe("user.created", func(e Event) { defer wg.Done(); fmt.Println("email:", e.Data) })
	bus.Subscribe("user.created", func(e Event) { defer wg.Done(); fmt.Println("analytics:", e.Data) })

	bus.Publish(Event{"user.created", map[string]string{"name": "Alice", "email": "a@b.com"}})
	wg.Wait()
}
```

### Q168. Circuit breaker pattern.
```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

type State int
const (Open State = iota; HalfOpen; Closed)

type CircuitBreaker struct {
	mu           sync.Mutex
	state        State
	failures     int
	maxFailures  int
	resetTimeout time.Duration
	lastFailure  time.Time
}

func NewCircuitBreaker(maxFailures int, timeout time.Duration) *CircuitBreaker {
	return &CircuitBreaker{state: Closed, maxFailures: maxFailures, resetTimeout: timeout}
}

func (cb *CircuitBreaker) Call(f func() error) error {
	cb.mu.Lock()
	defer cb.mu.Unlock()

	if cb.state == Open {
		if time.Since(cb.lastFailure) > cb.resetTimeout {
			cb.state = HalfOpen
		} else {
			return errors.New("circuit open")
		}
	}

	err := f()
	if err != nil {
		cb.failures++
		cb.lastFailure = time.Now()
		if cb.failures >= cb.maxFailures { cb.state = Open; fmt.Println("circuit opened") }
		return err
	}
	cb.failures = 0
	cb.state = Closed
	return nil
}

func main() {
	cb := NewCircuitBreaker(3, 100*time.Millisecond)
	fail := func() error { return errors.New("service unavailable") }

	for i := 0; i < 6; i++ {
		err := cb.Call(fail)
		fmt.Printf("call %d: %v\n", i+1, err)
	}
}
```

### Q169. Context propagation through layers.
```go
package main

import (
	"context"
	"fmt"
	"time"
)

type contextKey string
const traceKey contextKey = "trace_id"

func withTrace(ctx context.Context, traceID string) context.Context {
	return context.WithValue(ctx, traceKey, traceID)
}

func getTrace(ctx context.Context) string {
	if v, ok := ctx.Value(traceKey).(string); ok { return v }
	return "unknown"
}

func serviceA(ctx context.Context) error {
	fmt.Printf("[A] trace=%s\n", getTrace(ctx))
	return serviceB(ctx)
}

func serviceB(ctx context.Context) error {
	fmt.Printf("[B] trace=%s\n", getTrace(ctx))
	select {
	case <-ctx.Done(): return ctx.Err()
	case <-time.After(50 * time.Millisecond): return nil
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()
	ctx = withTrace(ctx, "trace-xyz-789")
	fmt.Println(serviceA(ctx))
}
```

### Q170. Retry with context.
```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

func retry(ctx context.Context, maxAttempts int, delay time.Duration, f func() error) error {
	var err error
	for attempt := 0; attempt < maxAttempts; attempt++ {
		if attempt > 0 {
			select {
			case <-ctx.Done(): return ctx.Err()
			case <-time.After(delay):
			}
		}
		if err = f(); err == nil { return nil }
		fmt.Printf("attempt %d failed: %v\n", attempt+1, err)
	}
	return fmt.Errorf("all %d attempts failed: %w", maxAttempts, err)
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	calls := 0
	err := retry(ctx, 4, 100*time.Millisecond, func() error {
		calls++
		if calls < 3 { return errors.New("temporary error") }
		return nil
	})
	fmt.Printf("result: err=%v, calls=%d\n", err, calls)
}
```

### Q171. Concurrent map reduce.
```go
package main

import (
	"fmt"
	"sync"
)

func parallelMap(input []int, workers int, f func(int) int) []int {
	result := make([]int, len(input))
	ch := make(chan struct{ idx, val int }, len(input))

	var wg sync.WaitGroup
	sem := make(chan struct{}, workers)

	for i, v := range input {
		wg.Add(1)
		go func(idx, val int) {
			defer wg.Done()
			sem <- struct{}{}
			defer func() { <-sem }()
			ch <- struct{ idx, val int }{idx, f(val)}
		}(i, v)
	}

	go func() { wg.Wait(); close(ch) }()

	for item := range ch { result[item.idx] = item.val }
	return result
}

func main() {
	input := []int{1, 2, 3, 4, 5, 6, 7, 8}
	result := parallelMap(input, 4, func(n int) int { return n * n })
	fmt.Println(result)
}
```

### Q172. Debounce function calls.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func debounce(f func(), delay time.Duration) func() {
	var mu sync.Mutex
	var timer *time.Timer
	return func() {
		mu.Lock()
		defer mu.Unlock()
		if timer != nil { timer.Stop() }
		timer = time.AfterFunc(delay, f)
	}
}

func main() {
	called := 0
	fn := debounce(func() { called++; fmt.Println("function called, count:", called) }, 100*time.Millisecond)

	// Rapid calls — only last one should fire
	for i := 0; i < 5; i++ {
		fn()
		time.Sleep(20 * time.Millisecond)
	}
	time.Sleep(200 * time.Millisecond)
	fmt.Println("total calls:", called) // should be 1
}
```

### Q173. Throttle function calls.
```go
package main

import (
	"fmt"
	"time"
)

func throttle(f func(), interval time.Duration) func() {
	lastCall := time.Time{}
	return func() {
		now := time.Now()
		if now.Sub(lastCall) >= interval {
			lastCall = now
			f()
		}
	}
}

func main() {
	throttled := throttle(func() { fmt.Println("called at", time.Now().Format("15:04:05.000")) },
		100*time.Millisecond)

	for i := 0; i < 8; i++ {
		throttled()
		time.Sleep(40 * time.Millisecond)
	}
}
```

### Q174. Concurrent cache with TTL.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type entry struct{ value interface{}; exp time.Time }

type TTLCache struct {
	mu    sync.RWMutex
	items map[string]entry
}

func NewTTLCache() *TTLCache { return &TTLCache{items: make(map[string]entry)} }

func (c *TTLCache) Set(k string, v interface{}, ttl time.Duration) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.items[k] = entry{v, time.Now().Add(ttl)}
}

func (c *TTLCache) Get(k string) (interface{}, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	e, ok := c.items[k]
	if !ok || time.Now().After(e.exp) { return nil, false }
	return e.value, true
}

func (c *TTLCache) Cleanup() {
	c.mu.Lock()
	defer c.mu.Unlock()
	for k, e := range c.items { if time.Now().After(e.exp) { delete(c.items, k) } }
}

func main() {
	cache := NewTTLCache()
	cache.Set("token", "abc123", 200*time.Millisecond)

	if v, ok := cache.Get("token"); ok { fmt.Println("found:", v) }

	time.Sleep(300 * time.Millisecond)

	if _, ok := cache.Get("token"); !ok { fmt.Println("expired") }
}
```

### Q175. Actor model with goroutines.
```go
package main

import (
	"fmt"
)

type Message struct{ Type string; Data interface{}; Reply chan interface{} }

type Actor struct{ mailbox chan Message }

func NewActor() *Actor {
	a := &Actor{mailbox: make(chan Message, 100)}
	go a.run()
	return a
}

func (a *Actor) run() {
	counter := 0
	for msg := range a.mailbox {
		switch msg.Type {
		case "inc": counter++
		case "get": msg.Reply <- counter
		case "reset": counter = 0
		}
	}
}

func (a *Actor) Send(t string, data interface{}) { a.mailbox <- Message{t, data, nil} }
func (a *Actor) Ask(t string) interface{} {
	reply := make(chan interface{}, 1)
	a.mailbox <- Message{t, nil, reply}
	return <-reply
}

func main() {
	actor := NewActor()
	actor.Send("inc", nil)
	actor.Send("inc", nil)
	actor.Send("inc", nil)
	fmt.Println("count:", actor.Ask("get"))
	actor.Send("reset", nil)
	fmt.Println("after reset:", actor.Ask("get"))
}
```

### Q176. Futures/promises pattern.
```go
package main

import (
	"fmt"
	"time"
)

type Future[T any] struct {
	result chan T
	err    chan error
}

func NewFuture[T any](f func() (T, error)) *Future[T] {
	fut := &Future[T]{result: make(chan T, 1), err: make(chan error, 1)}
	go func() {
		r, err := f()
		if err != nil { fut.err <- err } else { fut.result <- r }
	}()
	return fut
}

func (f *Future[T]) Get() (T, error) {
	select {
	case r := <-f.result: return r, nil
	case e := <-f.err: var zero T; return zero, e
	}
}

func main() {
	f := NewFuture(func() (string, error) {
		time.Sleep(100 * time.Millisecond)
		return "hello from the future!", nil
	})
	result, err := f.Get()
	fmt.Println(result, err)
}
```

### Q177. Streaming results with channels.
```go
package main

import (
	"fmt"
	"math"
)

func primes(max int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := 2; n <= max; n++ {
			isPrime := true
			for i := 2; i <= int(math.Sqrt(float64(n))); i++ {
				if n%i == 0 { isPrime = false; break }
			}
			if isPrime { out <- n }
		}
	}()
	return out
}

func take[T any](ch <-chan T, n int) []T {
	result := make([]T, 0, n)
	for v := range ch {
		result = append(result, v)
		if len(result) == n { break }
	}
	return result
}

func main() {
	p := primes(100)
	first10 := take(p, 10)
	fmt.Println(first10)
}
```

### Q178. Read from multiple channels with weighted priority.
```go
package main

import (
	"fmt"
)

func main() {
	high := make(chan string, 5)
	low := make(chan string, 5)

	for i := 0; i < 3; i++ { high <- fmt.Sprintf("high-%d", i) }
	for i := 0; i < 3; i++ { low <- fmt.Sprintf("low-%d", i) }

	process := func() {
		for {
			// Try high priority first
			select {
			case msg := <-high:
				fmt.Println("HIGH:", msg)
				continue
			default:
			}
			// Fall back to low
			select {
			case msg := <-low:
				fmt.Println("LOW:", msg)
			default:
				return // nothing left
			}
		}
	}
	process()
}
```

### Q179. Heartbeat goroutine.
```go
package main

import (
	"context"
	"fmt"
	"time"
)

func heartbeat(ctx context.Context, pulse time.Duration) (<-chan struct{}, <-chan time.Time) {
	heartbeatCh := make(chan struct{})
	work := make(chan time.Time)

	go func() {
		defer close(heartbeatCh)
		ticker := time.NewTicker(pulse)
		defer ticker.Stop()
		for {
			select {
			case <-ctx.Done(): return
			case t := <-ticker.C:
				select {
				case heartbeatCh <- struct{}{}: // non-blocking send
				default:
				}
				select {
				case work <- t:
				default:
				}
			}
		}
	}()
	return heartbeatCh, work
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 500*time.Millisecond)
	defer cancel()
	beats, _ := heartbeat(ctx, 100*time.Millisecond)
	for range beats { fmt.Println("beat at", time.Now().Format("15:04:05.000")) }
}
```

### Q180. Work stealing queue concept.
```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

type WorkQueue struct {
	tasks   chan func()
	done    int64
	workers int
}

func NewWorkQueue(workers int) *WorkQueue {
	wq := &WorkQueue{tasks: make(chan func(), workers*10), workers: workers}
	for i := 0; i < workers; i++ {
		go func() {
			for task := range wq.tasks {
				task()
				atomic.AddInt64(&wq.done, 1)
			}
		}()
	}
	return wq
}

func (wq *WorkQueue) Submit(f func()) { wq.tasks <- f }
func (wq *WorkQueue) Close()          { close(wq.tasks) }

func main() {
	var mu sync.Mutex
	results := []int{}
	wq := NewWorkQueue(4)

	for i := 0; i < 10; i++ {
		i := i
		wq.Submit(func() {
			mu.Lock()
			results = append(results, i*i)
			mu.Unlock()
		})
	}
	wq.Close()
	// Wait for completion
	for atomic.LoadInt64(&wq.done) < 10 {}
	fmt.Println("done:", wq.done, "results count:", len(results))
}
```
