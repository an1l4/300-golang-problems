## Topics 28–40 (Q181–Q300): CLI, Architecture, Patterns, Performance & Real-World

---

## TOPIC 28: CLI Tools (Q181–Q188)

### Q181. Build a CLI with subcommands using `flag`.
```go
package main

import (
	"flag"
	"fmt"
	"os"
)

func main() {
	if len(os.Args) < 2 {
		fmt.Println("Usage: app <command> [options]")
		fmt.Println("Commands: add, list, delete")
		os.Exit(1)
	}

	addCmd := flag.NewFlagSet("add", flag.ExitOnError)
	addName := addCmd.String("name", "", "item name")
	addValue := addCmd.Int("value", 0, "item value")

	listCmd := flag.NewFlagSet("list", flag.ExitOnError)
	listAll := listCmd.Bool("all", false, "list all items")

	switch os.Args[1] {
	case "add":
		addCmd.Parse(os.Args[2:])
		fmt.Printf("Adding: name=%s value=%d\n", *addName, *addValue)
	case "list":
		listCmd.Parse(os.Args[2:])
		fmt.Printf("Listing (all=%v)\n", *listAll)
	default:
		fmt.Fprintf(os.Stderr, "unknown command: %s\n", os.Args[1])
		os.Exit(1)
	}
}
```

### Q182. Read from stdin line by line.
```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

func main() {
	scanner := bufio.NewScanner(os.Stdin)
	lineNum := 0
	wordCount := 0

	for scanner.Scan() {
		line := scanner.Text()
		lineNum++
		words := strings.Fields(line)
		wordCount += len(words)
		fmt.Printf("%4d: %s\n", lineNum, line)
	}

	if err := scanner.Err(); err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}

	fmt.Fprintf(os.Stderr, "\n%d lines, %d words\n", lineNum, wordCount)
}
// Usage: echo "hello world\nfoo bar" | go run main.go
```

### Q183. Progress bar for CLI.
```go
package main

import (
	"fmt"
	"strings"
	"time"
)

func printProgress(current, total int, width int) {
	percent := float64(current) / float64(total)
	filled := int(percent * float64(width))
	bar := strings.Repeat("█", filled) + strings.Repeat("░", width-filled)
	fmt.Printf("\r[%s] %3.0f%% (%d/%d)", bar, percent*100, current, total)
}

func main() {
	total := 50
	for i := 0; i <= total; i++ {
		printProgress(i, total, 40)
		time.Sleep(50 * time.Millisecond)
	}
	fmt.Println("\nDone!")
}
```

### Q184. Colorized terminal output.
```go
package main

import "fmt"

const (
	Reset  = "\033[0m"
	Red    = "\033[31m"
	Green  = "\033[32m"
	Yellow = "\033[33m"
	Blue   = "\033[34m"
	Bold   = "\033[1m"
)

func colorize(color, text string) string { return color + text + Reset }

func printSuccess(msg string) { fmt.Println(colorize(Green, "✓ "+msg)) }
func printError(msg string)   { fmt.Println(colorize(Red, "✗ "+msg)) }
func printWarn(msg string)    { fmt.Println(colorize(Yellow, "⚠ "+msg)) }
func printInfo(msg string)    { fmt.Println(colorize(Blue, "ℹ "+msg)) }

func main() {
	printSuccess("Build successful")
	printError("Connection failed")
	printWarn("Config file not found, using defaults")
	printInfo("Server starting on :8080")
	fmt.Println(colorize(Bold, "Bold text"))
}
```

### Q185. Interactive CLI prompt.
```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

type CLI struct {
	scanner  *bufio.Scanner
	commands map[string]func([]string)
}

func NewCLI() *CLI {
	c := &CLI{
		scanner:  bufio.NewScanner(os.Stdin),
		commands: make(map[string]func([]string)),
	}
	c.commands["help"] = func(args []string) {
		fmt.Println("Available: help, echo, quit")
	}
	c.commands["echo"] = func(args []string) {
		fmt.Println(strings.Join(args, " "))
	}
	return c
}

func (c *CLI) Run() {
	for {
		fmt.Print("> ")
		if !c.scanner.Scan() { break }
		parts := strings.Fields(c.scanner.Text())
		if len(parts) == 0 { continue }
		if parts[0] == "quit" { fmt.Println("Bye!"); break }
		if fn, ok := c.commands[parts[0]]; ok {
			fn(parts[1:])
		} else {
			fmt.Printf("unknown command: %s\n", parts[0])
		}
	}
}

func main() { NewCLI().Run() }
```

### Q186. Table printer for CLI output.
```go
package main

import (
	"fmt"
	"strings"
)

type Table struct {
	headers []string
	rows    [][]string
}

func NewTable(headers ...string) *Table { return &Table{headers: headers} }
func (t *Table) AddRow(cols ...string)  { t.rows = append(t.rows, cols) }

func (t *Table) Print() {
	widths := make([]int, len(t.headers))
	for i, h := range t.headers { widths[i] = len(h) }
	for _, row := range t.rows {
		for i, col := range row {
			if len(col) > widths[i] { widths[i] = len(col) }
		}
	}
	sep := "+"
	for _, w := range widths { sep += strings.Repeat("-", w+2) + "+" }
	fmt.Println(sep)
	header := "|"
	for i, h := range t.headers { header += fmt.Sprintf(" %-*s |", widths[i], h) }
	fmt.Println(header)
	fmt.Println(sep)
	for _, row := range t.rows {
		line := "|"
		for i, col := range row { line += fmt.Sprintf(" %-*s |", widths[i], col) }
		fmt.Println(line)
	}
	fmt.Println(sep)
}

func main() {
	t := NewTable("Name", "Age", "City")
	t.AddRow("Alice", "25", "New York")
	t.AddRow("Bob", "30", "Los Angeles")
	t.AddRow("Charlie", "22", "Chicago")
	t.Print()
}
```

### Q187. Configuration from file and env vars.
```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
	"strconv"
)

type Config struct {
	Host     string `json:"host"`
	Port     int    `json:"port"`
	Debug    bool   `json:"debug"`
	Database string `json:"database"`
}

func LoadConfig(path string) (*Config, error) {
	cfg := &Config{Host: "localhost", Port: 8080} // defaults

	if data, err := os.ReadFile(path); err == nil {
		json.Unmarshal(data, cfg)
	}

	// Env vars override file config
	if v := os.Getenv("APP_HOST"); v != "" { cfg.Host = v }
	if v := os.Getenv("APP_PORT"); v != "" {
		if p, err := strconv.Atoi(v); err == nil { cfg.Port = p }
	}
	if v := os.Getenv("APP_DEBUG"); v == "true" { cfg.Debug = true }

	return cfg, nil
}

func main() {
	os.Setenv("APP_PORT", "9090")
	os.Setenv("APP_DEBUG", "true")

	cfg, _ := LoadConfig("config.json")
	fmt.Printf("%+v\n", cfg)
}
```

### Q188. Spinner animation.
```go
package main

import (
	"fmt"
	"time"
)

type Spinner struct {
	frames []string
	done   chan struct{}
}

func NewSpinner() *Spinner {
	return &Spinner{frames: []string{"⠋","⠙","⠹","⠸","⠼","⠴","⠦","⠧","⠇","⠏"}, done: make(chan struct{})}
}

func (s *Spinner) Start(msg string) {
	go func() {
		i := 0
		for {
			select {
			case <-s.done: fmt.Printf("\r%s\r", "                    "); return
			default:
				fmt.Printf("\r%s %s", s.frames[i%len(s.frames)], msg)
				time.Sleep(100 * time.Millisecond)
				i++
			}
		}
	}()
}

func (s *Spinner) Stop(msg string) {
	close(s.done)
	time.Sleep(150 * time.Millisecond)
	fmt.Printf("\r✓ %s\n", msg)
}

func main() {
	s := NewSpinner()
	s.Start("Loading data...")
	time.Sleep(2 * time.Second)
	s.Stop("Data loaded!")
}
```

---

## TOPIC 29: Project Structure & Architecture (Q189–Q196)

### Q189. Clean architecture — domain layer.
```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

// Domain entities
type UserID int64
type User struct {
	ID        UserID
	Name      string
	Email     string
	CreatedAt time.Time
}

// Domain errors
var (
	ErrUserNotFound    = errors.New("user not found")
	ErrEmailTaken      = errors.New("email already taken")
	ErrInvalidEmail    = errors.New("invalid email")
)

// Domain service interface (port)
type UserRepository interface {
	Save(ctx context.Context, u *User) error
	FindByID(ctx context.Context, id UserID) (*User, error)
	FindByEmail(ctx context.Context, email string) (*User, error)
}

// Use case
type CreateUserInput struct{ Name, Email string }

type UserService struct{ repo UserRepository }

func (s *UserService) CreateUser(ctx context.Context, input CreateUserInput) (*User, error) {
	if input.Email == "" { return nil, ErrInvalidEmail }

	if existing, _ := s.repo.FindByEmail(ctx, input.Email); existing != nil {
		return nil, ErrEmailTaken
	}

	u := &User{Name: input.Name, Email: input.Email, CreatedAt: time.Now()}
	if err := s.repo.Save(ctx, u); err != nil { return nil, err }
	return u, nil
}

// In-memory adapter
type InMemoryUserRepo struct {
	users  map[UserID]*User
	nextID UserID
}

func NewInMemoryUserRepo() *InMemoryUserRepo { return &InMemoryUserRepo{users: make(map[UserID]*User)} }

func (r *InMemoryUserRepo) Save(ctx context.Context, u *User) error {
	r.nextID++
	u.ID = r.nextID
	r.users[u.ID] = u
	return nil
}

func (r *InMemoryUserRepo) FindByID(ctx context.Context, id UserID) (*User, error) {
	if u, ok := r.users[id]; ok { return u, nil }
	return nil, ErrUserNotFound
}

func (r *InMemoryUserRepo) FindByEmail(ctx context.Context, email string) (*User, error) {
	for _, u := range r.users { if u.Email == email { return u, nil } }
	return nil, ErrUserNotFound
}

func main() {
	repo := NewInMemoryUserRepo()
	svc := &UserService{repo: repo}
	ctx := context.Background()

	u, err := svc.CreateUser(ctx, CreateUserInput{"Alice", "alice@example.com"})
	fmt.Println(u, err)

	_, err = svc.CreateUser(ctx, CreateUserInput{"Alice2", "alice@example.com"})
	fmt.Println(err) // email already taken
}
```

### Q190. Repository pattern with interface.
```go
package main

import (
	"context"
	"fmt"
	"sync"
)

type Product struct{ ID int; Name string; Price float64 }

type ProductRepository interface {
	FindAll(ctx context.Context) ([]Product, error)
	FindByID(ctx context.Context, id int) (*Product, error)
	Save(ctx context.Context, p *Product) error
	Delete(ctx context.Context, id int) error
}

type memProductRepo struct {
	mu      sync.RWMutex
	items   map[int]*Product
	counter int
}

func NewMemProductRepo() ProductRepository { return &memProductRepo{items: make(map[int]*Product)} }

func (r *memProductRepo) FindAll(ctx context.Context) ([]Product, error) {
	r.mu.RLock(); defer r.mu.RUnlock()
	result := make([]Product, 0, len(r.items))
	for _, p := range r.items { result = append(result, *p) }
	return result, nil
}

func (r *memProductRepo) FindByID(ctx context.Context, id int) (*Product, error) {
	r.mu.RLock(); defer r.mu.RUnlock()
	if p, ok := r.items[id]; ok { return p, nil }
	return nil, fmt.Errorf("product %d not found", id)
}

func (r *memProductRepo) Save(ctx context.Context, p *Product) error {
	r.mu.Lock(); defer r.mu.Unlock()
	if p.ID == 0 { r.counter++; p.ID = r.counter }
	r.items[p.ID] = p
	return nil
}

func (r *memProductRepo) Delete(ctx context.Context, id int) error {
	r.mu.Lock(); defer r.mu.Unlock()
	delete(r.items, id); return nil
}

func main() {
	repo := NewMemProductRepo()
	ctx := context.Background()
	repo.Save(ctx, &Product{Name: "Widget", Price: 9.99})
	repo.Save(ctx, &Product{Name: "Gadget", Price: 29.99})
	products, _ := repo.FindAll(ctx)
	for _, p := range products { fmt.Printf("[%d] %s $%.2f\n", p.ID, p.Name, p.Price) }
}
```

### Q191. Builder pattern.
```go
package main

import "fmt"

type Query struct {
	table      string
	conditions []string
	orderBy    string
	limit      int
	offset     int
}

type QueryBuilder struct{ q Query }

func NewQueryBuilder(table string) *QueryBuilder { return &QueryBuilder{q: Query{table: table}} }
func (b *QueryBuilder) Where(cond string) *QueryBuilder { b.q.conditions = append(b.q.conditions, cond); return b }
func (b *QueryBuilder) OrderBy(col string) *QueryBuilder { b.q.orderBy = col; return b }
func (b *QueryBuilder) Limit(n int) *QueryBuilder { b.q.limit = n; return b }
func (b *QueryBuilder) Offset(n int) *QueryBuilder { b.q.offset = n; return b }

func (b *QueryBuilder) Build() string {
	q := fmt.Sprintf("SELECT * FROM %s", b.q.table)
	if len(b.q.conditions) > 0 {
		q += " WHERE "
		for i, c := range b.q.conditions {
			if i > 0 { q += " AND " }
			q += c
		}
	}
	if b.q.orderBy != "" { q += " ORDER BY " + b.q.orderBy }
	if b.q.limit > 0 { q += fmt.Sprintf(" LIMIT %d", b.q.limit) }
	if b.q.offset > 0 { q += fmt.Sprintf(" OFFSET %d", b.q.offset) }
	return q
}

func main() {
	q := NewQueryBuilder("users").
		Where("age > 18").
		Where("active = true").
		OrderBy("name ASC").
		Limit(10).
		Offset(20).
		Build()
	fmt.Println(q)
}
```

### Q192. Observer pattern.
```go
package main

import "fmt"

type Event struct{ Name string; Data interface{} }
type Observer interface{ OnEvent(Event) }

type Subject struct{ observers []Observer }

func (s *Subject) Register(o Observer)  { s.observers = append(s.observers, o) }
func (s *Subject) Notify(e Event)       { for _, o := range s.observers { o.OnEvent(e) } }

type EmailNotifier struct{ email string }
func (e EmailNotifier) OnEvent(ev Event) { fmt.Printf("[Email to %s] %s: %v\n", e.email, ev.Name, ev.Data) }

type SlackNotifier struct{ channel string }
func (s SlackNotifier) OnEvent(ev Event) { fmt.Printf("[Slack #%s] %s: %v\n", s.channel, ev.Name, ev.Data) }

type OrderService struct{ Subject }

func (o *OrderService) PlaceOrder(orderID string) {
	// business logic...
	o.Notify(Event{"order.placed", map[string]string{"id": orderID}})
}

func main() {
	svc := &OrderService{}
	svc.Register(EmailNotifier{"admin@shop.com"})
	svc.Register(SlackNotifier{"orders"})
	svc.PlaceOrder("ORD-001")
	svc.PlaceOrder("ORD-002")
}
```

### Q193. Strategy pattern.
```go
package main

import (
	"fmt"
	"sort"
)

type SortStrategy interface{ Sort([]int) }

type BubbleSort struct{}
func (b BubbleSort) Sort(data []int) {
	n := len(data)
	for i := 0; i < n-1; i++ {
		for j := 0; j < n-i-1; j++ {
			if data[j] > data[j+1] { data[j], data[j+1] = data[j+1], data[j] }
		}
	}
}

type StdSort struct{}
func (s StdSort) Sort(data []int) { sort.Ints(data) }

type Sorter struct{ strategy SortStrategy }
func (s *Sorter) SetStrategy(st SortStrategy) { s.strategy = st }
func (s *Sorter) Sort(data []int)              { s.strategy.Sort(data) }

func main() {
	data := []int{64, 34, 25, 12, 22, 11, 90}
	sorter := &Sorter{}

	sorter.SetStrategy(BubbleSort{})
	sorter.Sort(data)
	fmt.Println("bubble:", data)

	data2 := []int{5, 3, 1, 4, 2}
	sorter.SetStrategy(StdSort{})
	sorter.Sort(data2)
	fmt.Println("std:", data2)
}
```

### Q194. Decorator pattern using interfaces.
```go
package main

import (
	"fmt"
	"strings"
	"time"
)

type TextProcessor interface{ Process(string) string }

type UpperCase struct{ next TextProcessor }
func (u UpperCase) Process(s string) string { s = strings.ToUpper(s); if u.next != nil { return u.next.Process(s) }; return s }

type Trim struct{ next TextProcessor }
func (t Trim) Process(s string) string { s = strings.TrimSpace(s); if t.next != nil { return t.next.Process(s) }; return s }

type Timed struct{ next TextProcessor; label string }
func (t Timed) Process(s string) string {
	start := time.Now()
	result := ""
	if t.next != nil { result = t.next.Process(s) }
	fmt.Printf("[%s] took %v\n", t.label, time.Since(start))
	return result
}

func main() {
	pipeline := Timed{
		next: Trim{next: UpperCase{}},
		label: "pipeline",
	}
	fmt.Println(pipeline.Process("  hello, world!  "))
}
```

### Q195. Command pattern — undo/redo.
```go
package main

import "fmt"

type Command interface{ Execute(); Undo() }

type TextEditor struct{ text string }
func (e *TextEditor) Text() string { return e.text }

type AppendCommand struct{ editor *TextEditor; text string }
func (c *AppendCommand) Execute() { c.editor.text += c.text }
func (c *AppendCommand) Undo()    { c.editor.text = c.editor.text[:len(c.editor.text)-len(c.text)] }

type History struct {
	commands []Command
	pos      int
}

func (h *History) Execute(cmd Command) { cmd.Execute(); h.commands = h.commands[:h.pos]; h.commands = append(h.commands, cmd); h.pos++ }
func (h *History) Undo() { if h.pos > 0 { h.pos--; h.commands[h.pos].Undo() } }
func (h *History) Redo() { if h.pos < len(h.commands) { h.commands[h.pos].Execute(); h.pos++ } }

func main() {
	editor := &TextEditor{}
	history := &History{}

	history.Execute(&AppendCommand{editor, "Hello"})
	history.Execute(&AppendCommand{editor, ", "})
	history.Execute(&AppendCommand{editor, "World!"})
	fmt.Println(editor.Text())

	history.Undo()
	fmt.Println(editor.Text())

	history.Undo()
	fmt.Println(editor.Text())

	history.Redo()
	fmt.Println(editor.Text())
}
```

### Q196. Middleware pipeline.
```go
package main

import "fmt"

type Handler func(interface{}) interface{}

type Middleware func(Handler) Handler

func Chain(h Handler, middlewares ...Middleware) Handler {
	for i := len(middlewares) - 1; i >= 0; i-- { h = middlewares[i](h) }
	return h
}

func Logger(next Handler) Handler {
	return func(req interface{}) interface{} {
		fmt.Printf("[LOG] request: %v\n", req)
		resp := next(req)
		fmt.Printf("[LOG] response: %v\n", resp)
		return resp
	}
}

func Validator(next Handler) Handler {
	return func(req interface{}) interface{} {
		if req == nil { return "error: nil request" }
		return next(req)
	}
}

func main() {
	handler := func(req interface{}) interface{} { return fmt.Sprintf("processed: %v", req) }
	chained := Chain(handler, Logger, Validator)
	chained("my request")
	chained(nil)
}
```

---

## TOPIC 30: Performance & Profiling (Q197–Q204)

### Q197. Benchmark with `testing.B` — string concatenation.
```go
package concat_test

import (
	"fmt"
	"strings"
	"testing"
)

func BenchmarkPlusConcatenation(b *testing.B) {
	s := ""
	for i := 0; i < b.N; i++ {
		s += "x"
		if len(s) > 1000 { s = "" }
	}
}

func BenchmarkBuilderConcatenation(b *testing.B) {
	var sb strings.Builder
	for i := 0; i < b.N; i++ {
		sb.WriteString("x")
		if sb.Len() > 1000 { sb.Reset() }
	}
}

func BenchmarkSprintfConcatenation(b *testing.B) {
	s := ""
	for i := 0; i < b.N; i++ {
		s = fmt.Sprintf("%s%s", s, "x")
		if len(s) > 1000 { s = "" }
	}
}
// Run: go test -bench=. -benchmem
```

### Q198. CPU profiling setup.
```go
package main

import (
	"fmt"
	"os"
	"runtime/pprof"
	"time"
)

func expensiveComputation() {
	result := 0
	for i := 0; i < 10_000_000; i++ { result += i * i }
	_ = result
}

func main() {
	// CPU profile
	f, _ := os.Create("cpu.prof")
	defer f.Close()
	pprof.StartCPUProfile(f)
	defer pprof.StopCPUProfile()

	start := time.Now()
	expensiveComputation()
	fmt.Printf("took: %v\n", time.Since(start))

	// View: go tool pprof cpu.prof
	// Then: top, web, list functionName
}
```

### Q199. Memory profiling.
```go
package main

import (
	"fmt"
	"os"
	"runtime"
	"runtime/pprof"
)

func allocateLots() [][]int {
	result := make([][]int, 0, 1000)
	for i := 0; i < 1000; i++ {
		result = append(result, make([]int, 1000))
	}
	return result
}

func main() {
	data := allocateLots()
	_ = data

	var m runtime.MemStats
	runtime.ReadMemStats(&m)
	fmt.Printf("Alloc: %v MB\n", m.Alloc/1024/1024)
	fmt.Printf("TotalAlloc: %v MB\n", m.TotalAlloc/1024/1024)
	fmt.Printf("Sys: %v MB\n", m.Sys/1024/1024)
	fmt.Printf("GC cycles: %v\n", m.NumGC)

	// Write heap profile
	f, _ := os.Create("mem.prof")
	defer f.Close()
	pprof.WriteHeapProfile(f)
	// View: go tool pprof mem.prof
}
```

### Q200. Escape analysis — stack vs heap.
```go
package main

import "fmt"

// Stays on stack — doesn't escape
func noEscape() int {
	x := 42
	return x
}

// Escapes to heap — address taken and returned
func escapes() *int {
	x := 42
	return &x
}

// Avoid allocation with pre-allocated slice
func sumPrealloc(n int) int {
	buf := make([]int, n) // pre-allocate
	for i := range buf { buf[i] = i }
	sum := 0
	for _, v := range buf { sum += v }
	return sum
}

func main() {
	fmt.Println(noEscape())
	fmt.Println(*escapes())
	fmt.Println(sumPrealloc(100))
	// Check: go build -gcflags="-m" main.go
}
```

### Q201. Object pooling with `sync.Pool`.
```go
package main

import (
	"bytes"
	"fmt"
	"sync"
	"testing"
)

var bufPool = sync.Pool{
	New: func() interface{} { return new(bytes.Buffer) },
}

func processWithPool(data string) string {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer bufPool.Put(buf)
	buf.WriteString("[processed] ")
	buf.WriteString(data)
	return buf.String()
}

func processWithoutPool(data string) string {
	buf := new(bytes.Buffer)
	buf.WriteString("[processed] ")
	buf.WriteString(data)
	return buf.String()
}

func BenchmarkWithPool(b *testing.B) {
	for i := 0; i < b.N; i++ { processWithPool("hello world") }
}

func BenchmarkWithoutPool(b *testing.B) {
	for i := 0; i < b.N; i++ { processWithoutPool("hello world") }
}

func main() { fmt.Println(processWithPool("test")) }
```

### Q202. Avoid reflection — use type assertions.
```go
package main

import (
	"fmt"
	"reflect"
	"testing"
)

type Animal interface{ Sound() string }
type Dog struct{}
func (d Dog) Sound() string { return "woof" }

// Slow — uses reflect
func soundReflect(v interface{}) string {
	val := reflect.ValueOf(v)
	m := val.MethodByName("Sound")
	return m.Call(nil)[0].String()
}

// Fast — uses type assertion
func soundAssert(a Animal) string { return a.Sound() }

func BenchmarkReflect(b *testing.B)  { for i := 0; i < b.N; i++ { soundReflect(Dog{}) } }
func BenchmarkAssert(b *testing.B)   { for i := 0; i < b.N; i++ { soundAssert(Dog{}) } }

func main() {
	fmt.Println(soundReflect(Dog{}))
	fmt.Println(soundAssert(Dog{}))
}
```

### Q203. Goroutine trace and runtime debug.
```go
package main

import (
	"fmt"
	"os"
	"runtime"
	"runtime/trace"
	"sync"
)

func main() {
	// Runtime trace
	f, _ := os.Create("trace.out")
	defer f.Close()
	trace.Start(f)
	defer trace.Stop()

	fmt.Println("NumCPU:", runtime.NumCPU())
	fmt.Println("GOMAXPROCS:", runtime.GOMAXPROCS(0))
	fmt.Println("NumGoroutine:", runtime.NumGoroutine())

	var wg sync.WaitGroup
	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			sum := 0
			for j := 0; j < 1_000_000; j++ { sum += j }
			_ = sum
		}(i)
	}
	wg.Wait()
	// View: go tool trace trace.out
}
```

### Q204. Inlining hints and SIMD-friendly code.
```go
package main

import "fmt"

// Inlineable — small, no loops
func add(a, b int) int { return a + b } //go:noinline alternative: //go:inline

// SIMD-friendly — sequential memory access
func sumSlice(s []int) int {
	sum := 0
	for i := 0; i < len(s); i++ { sum += s[i] }
	return sum
}

// Avoid bounds checks with local len
func sumFast(s []int) int {
	sum := 0
	n := len(s) // cached
	for i := 0; i < n; i++ { sum += s[i] }
	return sum
}

func main() {
	s := make([]int, 1_000_000)
	for i := range s { s[i] = i }
	fmt.Println(sumSlice(s))
	fmt.Println(sumFast(s))
	// Check inlining: go build -gcflags="-m=2" main.go
}
```

---

## TOPIC 31: Real-World Patterns (Q205–Q215)

### Q205. REST API handler with validation.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"strings"
)

type CreateProductRequest struct {
	Name  string  `json:"name"`
	Price float64 `json:"price"`
	Stock int     `json:"stock"`
}

func (r *CreateProductRequest) Validate() []string {
	var errs []string
	if strings.TrimSpace(r.Name) == "" { errs = append(errs, "name is required") }
	if r.Price <= 0 { errs = append(errs, "price must be positive") }
	if r.Stock < 0 { errs = append(errs, "stock cannot be negative") }
	return errs
}

func createProductHandler(w http.ResponseWriter, r *http.Request) {
	var req CreateProductRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, `{"error":"invalid JSON"}`, http.StatusBadRequest)
		return
	}
	if errs := req.Validate(); len(errs) > 0 {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusUnprocessableEntity)
		json.NewEncoder(w).Encode(map[string]interface{}{"errors": errs})
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]interface{}{"id": 1, "name": req.Name, "price": req.Price})
}

func main() {
	http.HandleFunc("POST /api/products", createProductHandler)
	fmt.Println("API at :8080")
	http.ListenAndServe(":8080", nil)
}
```

### Q206. JWT-like token generation (without external lib).
```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"strings"
	"time"
)

type Claims struct {
	UserID    int64  `json:"user_id"`
	Email     string `json:"email"`
	ExpiresAt int64  `json:"exp"`
}

func sign(payload string, secret []byte) string {
	mac := hmac.New(sha256.New, secret)
	mac.Write([]byte(payload))
	return base64.RawURLEncoding.EncodeToString(mac.Sum(nil))
}

func createToken(claims Claims, secret []byte) string {
	data, _ := json.Marshal(claims)
	payload := base64.RawURLEncoding.EncodeToString(data)
	sig := sign(payload, secret)
	return payload + "." + sig
}

func verifyToken(token string, secret []byte) (*Claims, error) {
	parts := strings.Split(token, ".")
	if len(parts) != 2 { return nil, fmt.Errorf("invalid token format") }
	if sign(parts[0], secret) != parts[1] { return nil, fmt.Errorf("invalid signature") }
	data, _ := base64.RawURLEncoding.DecodeString(parts[0])
	var claims Claims
	json.Unmarshal(data, &claims)
	if claims.ExpiresAt < time.Now().Unix() { return nil, fmt.Errorf("token expired") }
	return &claims, nil
}

func main() {
	secret := []byte("super-secret")
	claims := Claims{UserID: 42, Email: "alice@example.com", ExpiresAt: time.Now().Add(time.Hour).Unix()}
	token := createToken(claims, secret)
	fmt.Println("token:", token[:50]+"...")
	c, err := verifyToken(token, secret)
	fmt.Printf("claims: %+v err: %v\n", c, err)
}
```

### Q207. Event sourcing pattern.
```go
package main

import (
	"fmt"
	"time"
)

type EventType string
const (
	AccountOpened EventType = "account.opened"
	MoneyDeposited EventType = "money.deposited"
	MoneyWithdrawn EventType = "money.withdrawn"
)

type DomainEvent struct {
	Type      EventType
	Data      interface{}
	Timestamp time.Time
}

type Account struct {
	ID      string
	Balance float64
	events  []DomainEvent
}

func (a *Account) record(e DomainEvent) { a.events = append(a.events, e) }

func (a *Account) Open(id string) {
	a.ID = id
	a.record(DomainEvent{AccountOpened, map[string]string{"id": id}, time.Now()})
}

func (a *Account) Deposit(amount float64) error {
	if amount <= 0 { return fmt.Errorf("amount must be positive") }
	a.Balance += amount
	a.record(DomainEvent{MoneyDeposited, amount, time.Now()})
	return nil
}

func (a *Account) Withdraw(amount float64) error {
	if amount > a.Balance { return fmt.Errorf("insufficient funds") }
	a.Balance -= amount
	a.record(DomainEvent{MoneyWithdrawn, amount, time.Now()})
	return nil
}

func (a *Account) Events() []DomainEvent { return a.events }

func main() {
	acc := &Account{}
	acc.Open("ACC-001")
	acc.Deposit(1000)
	acc.Withdraw(250)
	acc.Deposit(500)

	fmt.Printf("Balance: $%.2f\n", acc.Balance)
	fmt.Printf("Events: %d\n", len(acc.Events()))
	for _, e := range acc.Events() {
		fmt.Printf("  [%s] %v\n", e.Type, e.Data)
	}
}
```

### Q208. In-memory message queue.
```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type Message struct {
	Topic   string
	Payload interface{}
}

type MessageQueue struct {
	mu          sync.Mutex
	subscribers map[string][]chan Message
}

func NewMessageQueue() *MessageQueue {
	return &MessageQueue{subscribers: make(map[string][]chan Message)}
}

func (q *MessageQueue) Subscribe(topic string, bufSize int) <-chan Message {
	ch := make(chan Message, bufSize)
	q.mu.Lock()
	q.subscribers[topic] = append(q.subscribers[topic], ch)
	q.mu.Unlock()
	return ch
}

func (q *MessageQueue) Publish(msg Message) {
	q.mu.Lock()
	defer q.mu.Unlock()
	for _, ch := range q.subscribers[msg.Topic] {
		select {
		case ch <- msg:
		default: // drop if full
		}
	}
}

func main() {
	mq := NewMessageQueue()
	ctx, cancel := context.WithTimeout(context.Background(), 500*time.Millisecond)
	defer cancel()

	ch := mq.Subscribe("orders", 10)

	var wg sync.WaitGroup
	wg.Add(1)
	go func() {
		defer wg.Done()
		for {
			select {
			case msg := <-ch: fmt.Printf("received: %v\n", msg.Payload)
			case <-ctx.Done(): return
			}
		}
	}()

	mq.Publish(Message{"orders", map[string]interface{}{"id": "ORD-1", "total": 99.99}})
	mq.Publish(Message{"orders", map[string]interface{}{"id": "ORD-2", "total": 45.50}})
	time.Sleep(100 * time.Millisecond)
	cancel()
	wg.Wait()
}
```

### Q209. Feature flags system.
```go
package main

import (
	"fmt"
	"sync"
)

type FeatureFlags struct {
	mu    sync.RWMutex
	flags map[string]bool
	rules map[string]func(userID int) bool
}

func NewFeatureFlags() *FeatureFlags {
	return &FeatureFlags{
		flags: make(map[string]bool),
		rules: make(map[string]func(int) bool),
	}
}

func (f *FeatureFlags) Enable(name string)  { f.mu.Lock(); defer f.mu.Unlock(); f.flags[name] = true }
func (f *FeatureFlags) Disable(name string) { f.mu.Lock(); defer f.mu.Unlock(); f.flags[name] = false }

func (f *FeatureFlags) AddRule(name string, rule func(int) bool) {
	f.mu.Lock(); defer f.mu.Unlock(); f.rules[name] = rule
}

func (f *FeatureFlags) IsEnabled(name string, userID int) bool {
	f.mu.RLock(); defer f.mu.RUnlock()
	if rule, ok := f.rules[name]; ok { return rule(userID) }
	return f.flags[name]
}

func main() {
	ff := NewFeatureFlags()
	ff.Enable("dark_mode")
	ff.Disable("beta_editor")

	// Gradual rollout: 10% of users (those with ID divisible by 10)
	ff.AddRule("new_dashboard", func(userID int) bool { return userID%10 == 0 })

	users := []int{1, 5, 10, 20, 33, 50}
	for _, uid := range users {
		fmt.Printf("user=%d dark_mode=%v new_dashboard=%v\n",
			uid, ff.IsEnabled("dark_mode", uid), ff.IsEnabled("new_dashboard", uid))
	}
}
```

### Q210. Task scheduler.
```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type Task struct {
	Name     string
	Interval time.Duration
	Fn       func()
}

type Scheduler struct {
	tasks  []Task
	cancel context.CancelFunc
	wg     sync.WaitGroup
}

func (s *Scheduler) Add(name string, interval time.Duration, fn func()) {
	s.tasks = append(s.tasks, Task{name, interval, fn})
}

func (s *Scheduler) Start() {
	ctx, cancel := context.WithCancel(context.Background())
	s.cancel = cancel

	for _, task := range s.tasks {
		task := task
		s.wg.Add(1)
		go func() {
			defer s.wg.Done()
			ticker := time.NewTicker(task.Interval)
			defer ticker.Stop()
			for {
				select {
				case <-ctx.Done(): return
				case <-ticker.C:
					fmt.Printf("[%s] running\n", task.Name)
					task.Fn()
				}
			}
		}()
	}
}

func (s *Scheduler) Stop() { s.cancel(); s.wg.Wait() }

func main() {
	s := &Scheduler{}
	s.Add("heartbeat", 100*time.Millisecond, func() { fmt.Println("  ♥") })
	s.Add("cleanup", 200*time.Millisecond, func() { fmt.Println("  🧹") })
	s.Start()
	time.Sleep(450 * time.Millisecond)
	s.Stop()
	fmt.Println("scheduler stopped")
}
```

### Q211. Graceful degradation pattern.
```go
package main

import (
	"errors"
	"fmt"
	"time"
)

type UserProfile struct{ Name, Email string }

// Primary: database
func fetchFromDB(id int) (*UserProfile, error) {
	// Simulate DB down
	return nil, errors.New("db connection failed")
}

// Secondary: cache
func fetchFromCache(id int) (*UserProfile, error) {
	return &UserProfile{Name: "Alice (cached)", Email: "alice@example.com"}, nil
}

// Fallback: static default
func defaultProfile(id int) *UserProfile {
	return &UserProfile{Name: fmt.Sprintf("User#%d", id), Email: "noreply@example.com"}
}

func getProfile(id int) *UserProfile {
	if p, err := fetchFromDB(id); err == nil { return p }
	fmt.Println("DB failed, trying cache...")

	if p, err := fetchFromCache(id); err == nil { return p }
	fmt.Println("Cache failed, using default...")

	return defaultProfile(id)
}

func main() {
	start := time.Now()
	profile := getProfile(42)
	fmt.Printf("Profile: %+v in %v\n", profile, time.Since(start))
}
```

### Q212. Data pipeline with stages.
```go
package main

import (
	"fmt"
	"strings"
)

type Record struct{ Raw, Cleaned, Category string; Score float64 }

func ingest(records []string) <-chan Record {
	out := make(chan Record)
	go func() {
		defer close(out)
		for _, r := range records { out <- Record{Raw: r} }
	}()
	return out
}

func clean(in <-chan Record) <-chan Record {
	out := make(chan Record)
	go func() {
		defer close(out)
		for r := range in {
			r.Cleaned = strings.TrimSpace(strings.ToLower(r.Raw))
			out <- r
		}
	}()
	return out
}

func categorize(in <-chan Record) <-chan Record {
	out := make(chan Record)
	go func() {
		defer close(out)
		for r := range in {
			if strings.Contains(r.Cleaned, "error") { r.Category = "error"; r.Score = 0.9 } else { r.Category = "info"; r.Score = 0.1 }
			out <- r
		}
	}()
	return out
}

func main() {
	raw := []string{"  INFO server started  ", " ERROR connection refused ", " INFO request processed "}
	pipeline := categorize(clean(ingest(raw)))
	for r := range pipeline {
		fmt.Printf("[%s|%.1f] %s\n", r.Category, r.Score, r.Cleaned)
	}
}
```

### Q213. Health check endpoint.
```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type HealthStatus struct {
	Status    string            `json:"status"`
	Timestamp string            `json:"timestamp"`
	Checks    map[string]string `json:"checks"`
}

type HealthChecker func(ctx context.Context) error

var checks = map[string]HealthChecker{
	"database": func(ctx context.Context) error {
		// simulate DB ping
		select { case <-ctx.Done(): return ctx.Err(); case <-time.After(10*time.Millisecond): return nil }
	},
	"cache": func(ctx context.Context) error { return nil },
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
	ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
	defer cancel()

	status := HealthStatus{
		Status:    "ok",
		Timestamp: time.Now().UTC().Format(time.RFC3339),
		Checks:    make(map[string]string),
	}

	for name, check := range checks {
		if err := check(ctx); err != nil {
			status.Checks[name] = "fail: " + err.Error()
			status.Status = "degraded"
		} else {
			status.Checks[name] = "ok"
		}
	}

	code := http.StatusOK
	if status.Status != "ok" { code = http.StatusServiceUnavailable }
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(code)
	json.NewEncoder(w).Encode(status)
}

func main() {
	http.HandleFunc("/health", healthHandler)
	fmt.Println("Health check at :8080/health")
	http.ListenAndServe(":8080", nil)
}
```

### Q214. Configuration validation with struct tags.
```go
package main

import (
	"fmt"
	"reflect"
	"strconv"
	"strings"
)

type ServerConfig struct {
	Host    string `validate:"required"`
	Port    int    `validate:"min=1,max=65535"`
	Timeout int    `validate:"min=1"`
	Debug   bool
}

func validate(v interface{}) []string {
	var errs []string
	t := reflect.TypeOf(v)
	val := reflect.ValueOf(v)

	for i := 0; i < t.NumField(); i++ {
		field := t.Field(i)
		tag := field.Tag.Get("validate")
		if tag == "" { continue }

		fieldVal := val.Field(i)
		rules := strings.Split(tag, ",")

		for _, rule := range rules {
			if rule == "required" {
				if fieldVal.String() == "" {
					errs = append(errs, field.Name+" is required")
				}
			}
			if strings.HasPrefix(rule, "min=") {
				min, _ := strconv.Atoi(strings.TrimPrefix(rule, "min="))
				if fieldVal.Kind() == reflect.Int && int(fieldVal.Int()) < min {
					errs = append(errs, fmt.Sprintf("%s must be >= %d", field.Name, min))
				}
			}
			if strings.HasPrefix(rule, "max=") {
				max, _ := strconv.Atoi(strings.TrimPrefix(rule, "max="))
				if fieldVal.Kind() == reflect.Int && int(fieldVal.Int()) > max {
					errs = append(errs, fmt.Sprintf("%s must be <= %d", field.Name, max))
				}
			}
		}
	}
	return errs
}

func main() {
	cfg := ServerConfig{Host: "", Port: 99999, Timeout: 0}
	errs := validate(cfg)
	for _, e := range errs { fmt.Println("❌", e) }

	validCfg := ServerConfig{Host: "localhost", Port: 8080, Timeout: 30}
	fmt.Println("valid?", len(validate(validCfg)) == 0)
}
```

### Q215. Pagination helper.
```go
package main

import (
	"fmt"
	"math"
)

type Pagination struct {
	Page       int
	PageSize   int
	TotalItems int
}

func (p Pagination) TotalPages() int { return int(math.Ceil(float64(p.TotalItems) / float64(p.PageSize))) }
func (p Pagination) Offset() int     { return (p.Page - 1) * p.PageSize }
func (p Pagination) HasNext() bool   { return p.Page < p.TotalPages() }
func (p Pagination) HasPrev() bool   { return p.Page > 1 }

func paginate[T any](items []T, p Pagination) []T {
	start := p.Offset()
	if start >= len(items) { return nil }
	end := start + p.PageSize
	if end > len(items) { end = len(items) }
	return items[start:end]
}

func main() {
	items := make([]int, 100)
	for i := range items { items[i] = i + 1 }

	p := Pagination{Page: 3, PageSize: 10, TotalItems: len(items)}
	page := paginate(items, p)

	fmt.Printf("Page %d/%d (items: %v)\n", p.Page, p.TotalPages(), page)
	fmt.Printf("HasPrev: %v HasNext: %v Offset: %d\n", p.HasPrev(), p.HasNext(), p.Offset())
}
```

---

## TOPIC 32: `text/template` and `html/template` (Q216–Q220)

### Q216. Basic text template.
```go
package main

import (
	"os"
	"text/template"
)

type Person struct{ Name, City string; Age int }

func main() {
	tmpl := template.Must(template.New("person").Parse(`
Name: {{.Name}}
Age:  {{.Age}}
City: {{.City}}
{{if ge .Age 18}}Adult{{else}}Minor{{end}}
`))

	p := Person{"Alice", "New York", 25}
	tmpl.Execute(os.Stdout, p)
}
```

### Q217. Template with range and functions.
```go
package main

import (
	"os"
	"strings"
	"text/template"
)

func main() {
	funcs := template.FuncMap{
		"upper":  strings.ToUpper,
		"repeat": strings.Repeat,
	}

	tmpl := template.Must(template.New("list").Funcs(funcs).Parse(`
Items ({{len .}}):
{{range $i, $item := .}}- {{$i}}: {{upper $item}}
{{end}}{{repeat "-" 20}}
`))

	items := []string{"apple", "banana", "cherry"}
	tmpl.Execute(os.Stdout, items)
}
```

### Q218. HTML template with XSS protection.
```go
package main

import (
	"html/template"
	"net/http"
)

type PageData struct {
	Title   string
	Content string
	Items   []string
}

var tmpl = template.Must(template.New("page").Parse(`
<!DOCTYPE html>
<html>
<head><title>{{.Title}}</title></head>
<body>
  <h1>{{.Title}}</h1>
  <p>{{.Content}}</p>
  <ul>
    {{range .Items}}<li>{{.}}</li>{{end}}
  </ul>
</body>
</html>
`))

func handler(w http.ResponseWriter, r *http.Request) {
	// html/template auto-escapes — <script> injection is safe
	data := PageData{
		Title:   "Go Templates",
		Content: "<script>alert('xss')</script>", // will be escaped!
		Items:   []string{"Go", "Templates", "Are", "Safe"},
	}
	tmpl.Execute(w, data)
}

func main() {
	http.HandleFunc("/", handler)
	http.ListenAndServe(":8080", nil)
}
```

### Q219. Email template generation.
```go
package main

import (
	"bytes"
	"fmt"
	"text/template"
)

const emailTmpl = `Subject: Welcome, {{.Name}}!

Dear {{.Name}},

Thank you for joining {{.AppName}}. Your account has been created with:
  Email:    {{.Email}}
  Plan:     {{.Plan}}

Get started: {{.BaseURL}}/dashboard

Best regards,
The {{.AppName}} Team
`

type EmailData struct {
	Name, Email, Plan, AppName, BaseURL string
}

func renderEmail(data EmailData) (string, error) {
	tmpl, err := template.New("email").Parse(emailTmpl)
	if err != nil { return "", err }
	var buf bytes.Buffer
	err = tmpl.Execute(&buf, data)
	return buf.String(), err
}

func main() {
	email, _ := renderEmail(EmailData{
		Name: "Alice", Email: "alice@example.com",
		Plan: "Pro", AppName: "GoApp", BaseURL: "https://goapp.io",
	})
	fmt.Println(email)
}
```

### Q220. Template inheritance (base + child).
```go
package main

import (
	"os"
	"text/template"
)

const baseTmpl = `=== {{template "title" .}} ===
{{template "content" .}}
=== Footer ===
`

const pageTmpl = `{{define "title"}}{{.Title}}{{end}}
{{define "content"}}
{{range .Lines}}- {{.}}
{{end}}
{{end}}`

func main() {
	base := template.Must(template.New("base").Parse(baseTmpl))
	template.Must(base.New("page").Parse(pageTmpl))

	data := struct {
		Title string
		Lines []string
	}{"My Page", []string{"Line one", "Line two", "Line three"}}

	base.Execute(os.Stdout, data)
}
```

---

## TOPIC 33: `net` Package & Networking (Q221–Q227)

### Q221. TCP server and client.
```go
package main

import (
	"bufio"
	"fmt"
	"net"
	"strings"
	"time"
)

func startServer(addr string) {
	ln, err := net.Listen("tcp", addr)
	if err != nil { panic(err) }
	defer ln.Close()
	fmt.Println("server listening on", addr)

	for {
		conn, err := ln.Accept()
		if err != nil { return }
		go handleConn(conn)
	}
}

func handleConn(conn net.Conn) {
	defer conn.Close()
	scanner := bufio.NewScanner(conn)
	for scanner.Scan() {
		line := scanner.Text()
		fmt.Printf("server received: %s\n", line)
		conn.Write([]byte("echo: " + strings.ToUpper(line) + "\n"))
	}
}

func main() {
	go startServer(":9001")
	time.Sleep(100 * time.Millisecond)

	conn, _ := net.Dial("tcp", ":9001")
	defer conn.Close()

	fmt.Fprintf(conn, "hello go networking\n")
	time.Sleep(100 * time.Millisecond)

	buf := make([]byte, 256)
	n, _ := conn.Read(buf)
	fmt.Printf("client received: %s", buf[:n])
}
```

### Q222. UDP server and client.
```go
package main

import (
	"fmt"
	"net"
	"time"
)

func main() {
	addr, _ := net.ResolveUDPAddr("udp", ":9002")
	server, _ := net.ListenUDP("udp", addr)
	defer server.Close()

	go func() {
		buf := make([]byte, 1024)
		for {
			n, clientAddr, err := server.ReadFromUDP(buf)
			if err != nil { return }
			fmt.Printf("server got: %s from %s\n", buf[:n], clientAddr)
			server.WriteToUDP([]byte("pong"), clientAddr)
		}
	}()

	time.Sleep(50 * time.Millisecond)

	clientAddr, _ := net.ResolveUDPAddr("udp", ":9002")
	client, _ := net.DialUDP("udp", nil, clientAddr)
	defer client.Close()

	client.Write([]byte("ping"))
	buf := make([]byte, 1024)
	n, _ := client.Read(buf)
	fmt.Printf("client got: %s\n", buf[:n])
}
```

### Q223. WebSocket-like long polling.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type SSEServer struct {
	clients map[chan string]struct{}
}

func NewSSEServer() *SSEServer { return &SSEServer{clients: make(map[chan string]struct{})} }

func (s *SSEServer) Subscribe(w http.ResponseWriter, r *http.Request) {
	flusher, ok := w.(http.Flusher)
	if !ok { http.Error(w, "streaming unsupported", http.StatusInternalServerError); return }

	w.Header().Set("Content-Type", "text/event-stream")
	w.Header().Set("Cache-Control", "no-cache")

	ch := make(chan string, 10)
	s.clients[ch] = struct{}{}
	defer delete(s.clients, ch)

	for {
		select {
		case msg := <-ch:
			fmt.Fprintf(w, "data: %s\n\n", msg)
			flusher.Flush()
		case <-r.Context().Done(): return
		}
	}
}

func (s *SSEServer) Broadcast(msg interface{}) {
	data, _ := json.Marshal(msg)
	for ch := range s.clients {
		select { case ch <- string(data): default: }
	}
}

func main() {
	sse := NewSSEServer()
	http.HandleFunc("/events", sse.Subscribe)

	go func() {
		tick := time.NewTicker(time.Second)
		for t := range tick.C {
			sse.Broadcast(map[string]string{"time": t.Format("15:04:05")})
		}
	}()

	fmt.Println("SSE server at :8080/events")
	http.ListenAndServe(":8080", nil)
}
```

### Q224. DNS lookup.
```go
package main

import (
	"fmt"
	"net"
)

func main() {
	// Lookup IP addresses
	ips, err := net.LookupHost("google.com")
	if err != nil { fmt.Println("error:", err); return }
	fmt.Println("IPs:", ips)

	// Reverse lookup
	hosts, _ := net.LookupAddr("8.8.8.8")
	fmt.Println("reverse:", hosts)

	// MX records
	mx, _ := net.LookupMX("gmail.com")
	for _, m := range mx[:2] {
		fmt.Printf("MX: %s (pref: %d)\n", m.Host, m.Pref)
	}

	// Parse IP
	ip := net.ParseIP("192.168.1.1")
	fmt.Println("IP:", ip, "is IPv4:", ip.To4() != nil)
}
```

### Q225. HTTP proxy.
```go
package main

import (
	"fmt"
	"io"
	"net/http"
)

func proxyHandler(w http.ResponseWriter, r *http.Request) {
	target := r.URL.Query().Get("url")
	if target == "" { http.Error(w, "missing url param", http.StatusBadRequest); return }

	resp, err := http.Get(target)
	if err != nil { http.Error(w, err.Error(), http.StatusBadGateway); return }
	defer resp.Body.Close()

	for k, v := range resp.Header { w.Header()[k] = v }
	w.WriteHeader(resp.StatusCode)
	io.Copy(w, resp.Body)
}

func main() {
	http.HandleFunc("/proxy", proxyHandler)
	fmt.Println("Proxy server at :8080/proxy?url=https://example.com")
	http.ListenAndServe(":8080", nil)
}
```

### Q226. Port scanner.
```go
package main

import (
	"fmt"
	"net"
	"sort"
	"sync"
	"time"
)

func scanPort(host string, port int) bool {
	addr := fmt.Sprintf("%s:%d", host, port)
	conn, err := net.DialTimeout("tcp", addr, 500*time.Millisecond)
	if err != nil { return false }
	conn.Close()
	return true
}

func scanPorts(host string, from, to int) []int {
	var mu sync.Mutex
	var open []int
	var wg sync.WaitGroup
	sem := make(chan struct{}, 100)

	for port := from; port <= to; port++ {
		wg.Add(1)
		port := port
		go func() {
			defer wg.Done()
			sem <- struct{}{}
			defer func() { <-sem }()
			if scanPort(host, port) {
				mu.Lock()
				open = append(open, port)
				mu.Unlock()
			}
		}()
	}
	wg.Wait()
	sort.Ints(open)
	return open
}

func main() {
	fmt.Println("Scanning localhost ports 8000-9000...")
	open := scanPorts("localhost", 8000, 9000)
	if len(open) == 0 { fmt.Println("no open ports found") } else { fmt.Println("open:", open) }
}
```

### Q227. Simple load balancer (round-robin).
```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httputil"
	"net/url"
	"sync/atomic"
)

type LoadBalancer struct {
	backends []*url.URL
	counter  uint64
}

func NewLoadBalancer(addrs []string) *LoadBalancer {
	lb := &LoadBalancer{}
	for _, addr := range addrs {
		u, _ := url.Parse(addr)
		lb.backends = append(lb.backends, u)
	}
	return lb
}

func (lb *LoadBalancer) next() *url.URL {
	idx := atomic.AddUint64(&lb.counter, 1) % uint64(len(lb.backends))
	return lb.backends[idx]
}

func (lb *LoadBalancer) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	target := lb.next()
	fmt.Printf("routing to %s\n", target.Host)
	proxy := httputil.NewSingleHostReverseProxy(target)
	r.Host = target.Host
	proxy.ServeHTTP(w, r)
}

func main() {
	lb := NewLoadBalancer([]string{
		"http://localhost:8081",
		"http://localhost:8082",
		"http://localhost:8083",
	})
	fmt.Println("Load balancer at :8080")
	http.ListenAndServe(":8080", lb)
}
```

---

## TOPIC 34: Testing Advanced (Q228–Q235)

### Q228. Subtests with `t.Run`.
```go
package main

import (
	"fmt"
	"testing"
)

func isPalindrome(s string) bool {
	runes := []rune(s)
	for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
		if runes[i] != runes[j] { return false }
	}
	return true
}

func TestIsPalindrome(t *testing.T) {
	t.Run("simple", func(t *testing.T) {
		if !isPalindrome("racecar") { t.Error("expected true") }
	})
	t.Run("empty", func(t *testing.T) {
		if !isPalindrome("") { t.Error("expected true for empty") }
	})
	t.Run("unicode", func(t *testing.T) {
		if !isPalindrome("上海自来水来自海上") { t.Error("expected true") }
	})
	t.Run("not palindrome", func(t *testing.T) {
		if isPalindrome("hello") { t.Error("expected false") }
	})
}

func main() { fmt.Println(isPalindrome("racecar"), isPalindrome("hello")) }
```

### Q229. Test fixtures and setup/teardown.
```go
package main

import (
	"database/sql"
	"fmt"
	"testing"

	_ "github.com/mattn/go-sqlite3"
)

type TestDB struct{ *sql.DB }

func setupTestDB(t *testing.T) *TestDB {
	t.Helper()
	db, err := sql.Open("sqlite3", ":memory:")
	if err != nil { t.Fatal(err) }
	db.Exec("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
	t.Cleanup(func() { db.Close() })
	return &TestDB{db}
}

func (db *TestDB) SeedUser(t *testing.T, name string) int64 {
	t.Helper()
	result, _ := db.Exec("INSERT INTO users (name) VALUES (?)", name)
	id, _ := result.LastInsertId()
	return id
}

func TestUserQuery(t *testing.T) {
	db := setupTestDB(t)
	id := db.SeedUser(t, "Alice")

	var name string
	db.QueryRow("SELECT name FROM users WHERE id = ?", id).Scan(&name)
	if name != "Alice" { t.Errorf("got %s, want Alice", name) }
	fmt.Println("test passed:", name)
}

func main() { fmt.Println("Run: go test ./...") }
```

### Q230. Golden file testing.
```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"testing"
)

func generateReport(data map[string]int) string {
	result := "=== Report ===\n"
	for k, v := range data { result += fmt.Sprintf("%s: %d\n", k, v) }
	return result
}

func TestGenerateReport(t *testing.T) {
	data := map[string]int{"users": 100, "orders": 50, "products": 200}
	got := generateReport(data)

	golden := filepath.Join("testdata", "report.golden")

	if os.Getenv("UPDATE_GOLDEN") == "true" {
		os.MkdirAll("testdata", 0755)
		os.WriteFile(golden, []byte(got), 0644)
		t.Log("updated golden file")
		return
	}

	want, err := os.ReadFile(golden)
	if err != nil { t.Skipf("golden file not found, run with UPDATE_GOLDEN=true to create") }

	if got != string(want) { t.Errorf("output mismatch\ngot:\n%s\nwant:\n%s", got, want) }
}

func main() { fmt.Println("Run: go test ./...") }
```

### Q231. Fuzzing with `testing.F` (Go 1.18+).
```go
package main

import (
	"fmt"
	"testing"
	"unicode/utf8"
)

func reverseString(s string) string {
	if !utf8.ValidString(s) { return s }
	runes := []rune(s)
	for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 { runes[i], runes[j] = runes[j], runes[i] }
	return string(runes)
}

func FuzzReverse(f *testing.F) {
	// Seed corpus
	f.Add("Hello")
	f.Add("世界")
	f.Add("")

	f.Fuzz(func(t *testing.T, s string) {
		rev := reverseString(s)
		// Double-reverse should return original
		if reverseString(rev) != s {
			t.Errorf("double reverse of %q = %q", s, reverseString(rev))
		}
		// Result should be valid UTF-8
		if !utf8.ValidString(rev) {
			t.Errorf("reverse of %q is invalid UTF-8", s)
		}
	})
}

func main() {
	fmt.Println(reverseString("Hello, 世界"))
	// Run fuzz: go test -fuzz=FuzzReverse -fuzztime=30s
}
```

### Q232. Race condition detection.
```go
package main

import (
	"fmt"
	"sync"
	"testing"
)

// BUG: race condition
type UnsafeCounter struct{ n int }
func (c *UnsafeCounter) Inc() { c.n++ }

// FIXED: with mutex
type SafeCounter struct{ mu sync.Mutex; n int }
func (c *SafeCounter) Inc() { c.mu.Lock(); defer c.mu.Unlock(); c.n++ }

func TestRaceCondition(t *testing.T) {
	var wg sync.WaitGroup
	c := &SafeCounter{}
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() { defer wg.Done(); c.Inc() }()
	}
	wg.Wait()
	if c.n != 1000 { t.Errorf("got %d, want 1000", c.n) }
}

func main() {
	fmt.Println("Run: go test -race ./...")
}
```

### Q233. Property-based testing with invariants.
```go
package main

import (
	"fmt"
	"math/rand"
	"sort"
	"testing"
)

func quickSort(arr []int) []int {
	if len(arr) <= 1 { return arr }
	pivot := arr[len(arr)/2]
	var left, mid, right []int
	for _, v := range arr {
		switch {
		case v < pivot: left = append(left, v)
		case v == pivot: mid = append(mid, v)
		default: right = append(right, v)
		}
	}
	result := quickSort(left)
	result = append(result, mid...)
	return append(result, quickSort(right)...)
}

func TestQuickSortProperties(t *testing.T) {
	rng := rand.New(rand.NewSource(42))

	for i := 0; i < 100; i++ {
		n := rng.Intn(100)
		input := make([]int, n)
		for j := range input { input[j] = rng.Intn(1000) - 500 }

		got := quickSort(append([]int{}, input...))

		// Property 1: same length
		if len(got) != len(input) { t.Errorf("length mismatch") }

		// Property 2: sorted
		if !sort.IntsAreSorted(got) { t.Errorf("not sorted: %v", got) }

		// Property 3: same elements (use stdlib as oracle)
		expected := append([]int{}, input...)
		sort.Ints(expected)
		for j := range expected {
			if got[j] != expected[j] { t.Errorf("element mismatch at %d", j) }
		}
	}
	fmt.Println("all property tests passed")
}

func main() { fmt.Println(quickSort([]int{3, 1, 4, 1, 5, 9, 2, 6})) }
```

### Q234. Test coverage analysis.
```go
// math.go
package math

func Abs(n int) int { if n < 0 { return -n }; return n }
func Max(a, b int) int { if a > b { return a }; return b }
func Min(a, b int) int { if a < b { return a }; return b }
func Clamp(val, min, max int) int {
	if val < min { return min }
	if val > max { return max }
	return val
}

// math_test.go
package math_test
// import . "yourmod/math"
// func TestAll(t *testing.T) {
//   tests := []struct{fn string; got, want int}{
//     ...
//   }
// }
// Run: go test -cover ./...
// Run: go test -coverprofile=coverage.out ./...
// Run: go tool cover -html=coverage.out
```

### Q235. Integration test with real HTTP server.
```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

type App struct{ mux *http.ServeMux }

func NewApp() *App {
	app := &App{mux: http.NewServeMux()}
	app.mux.HandleFunc("GET /ping", func(w http.ResponseWriter, r *http.Request) {
		json.NewEncoder(w).Encode(map[string]string{"message": "pong"})
	})
	app.mux.HandleFunc("POST /echo", func(w http.ResponseWriter, r *http.Request) {
		var body map[string]interface{}
		json.NewDecoder(r.Body).Decode(&body)
		json.NewEncoder(w).Encode(body)
	})
	return app
}

func TestIntegration(t *testing.T) {
	app := NewApp()
	srv := httptest.NewServer(app.mux)
	defer srv.Close()

	// Test GET /ping
	resp, _ := http.Get(srv.URL + "/ping")
	var body map[string]string
	json.NewDecoder(resp.Body).Decode(&body)
	if body["message"] != "pong" { t.Errorf("expected pong, got %s", body["message"]) }

	// Test POST /echo
	payload := `{"key":"value"}`
	resp2, _ := http.Post(srv.URL+"/echo", "application/json", strings.NewReader(payload))
	var echo map[string]interface{}
	json.NewDecoder(resp2.Body).Decode(&echo)
	if echo["key"] != "value" { t.Errorf("echo mismatch: %v", echo) }

	fmt.Println("integration tests passed")
}

func main() { fmt.Println("Run: go test ./...") }
```

---

## TOPIC 35: Reflection & Code Generation (Q236–Q241)

### Q236. Deep copy using reflection.
```go
package main

import (
	"fmt"
	"reflect"
)

func deepCopy(src interface{}) interface{} {
	srcVal := reflect.ValueOf(src)
	if srcVal.Kind() == reflect.Ptr {
		srcVal = srcVal.Elem()
	}
	dst := reflect.New(srcVal.Type()).Elem()
	deepCopyValue(dst, srcVal)
	return dst.Interface()
}

func deepCopyValue(dst, src reflect.Value) {
	switch src.Kind() {
	case reflect.Struct:
		for i := 0; i < src.NumField(); i++ {
			deepCopyValue(dst.Field(i), src.Field(i))
		}
	case reflect.Slice:
		if src.IsNil() { return }
		dst.Set(reflect.MakeSlice(src.Type(), src.Len(), src.Cap()))
		for i := 0; i < src.Len(); i++ { deepCopyValue(dst.Index(i), src.Index(i)) }
	case reflect.Map:
		if src.IsNil() { return }
		dst.Set(reflect.MakeMap(src.Type()))
		for _, k := range src.MapKeys() {
			v := reflect.New(src.MapIndex(k).Type()).Elem()
			deepCopyValue(v, src.MapIndex(k))
			dst.SetMapIndex(k, v)
		}
	default:
		dst.Set(src)
	}
}

type Config struct{ Name string; Tags []string; Meta map[string]int }

func main() {
	orig := Config{"app", []string{"a", "b"}, map[string]int{"x": 1}}
	copy := deepCopy(orig).(Config)
	copy.Tags[0] = "MODIFIED"
	fmt.Println("orig tags:", orig.Tags)  // unchanged
	fmt.Println("copy tags:", copy.Tags)  // modified
}
```

### Q237. Implement `Stringer` using reflection.
```go
package main

import (
	"fmt"
	"reflect"
	"strings"
)

func structToString(v interface{}) string {
	t := reflect.TypeOf(v)
	val := reflect.ValueOf(v)
	if t.Kind() == reflect.Ptr { t = t.Elem(); val = val.Elem() }

	var parts []string
	for i := 0; i < t.NumField(); i++ {
		f := t.Field(i)
		if !f.IsExported() { continue }
		parts = append(parts, fmt.Sprintf("%s:%v", f.Name, val.Field(i)))
	}
	return t.Name() + "{" + strings.Join(parts, " ") + "}"
}

type Point struct{ X, Y int }
type Employee struct{ Name string; Age int; Salary float64 }

func main() {
	fmt.Println(structToString(Point{3, 4}))
	fmt.Println(structToString(Employee{"Alice", 30, 95000}))
}
```

### Q238. Dynamic struct field access.
```go
package main

import (
	"fmt"
	"reflect"
)

func getField(obj interface{}, name string) (interface{}, bool) {
	v := reflect.ValueOf(obj)
	if v.Kind() == reflect.Ptr { v = v.Elem() }
	f := v.FieldByName(name)
	if !f.IsValid() { return nil, false }
	return f.Interface(), true
}

func setField(obj interface{}, name string, value interface{}) bool {
	v := reflect.ValueOf(obj)
	if v.Kind() != reflect.Ptr { return false }
	v = v.Elem()
	f := v.FieldByName(name)
	if !f.IsValid() || !f.CanSet() { return false }
	f.Set(reflect.ValueOf(value))
	return true
}

type Config struct{ Host string; Port int; Debug bool }

func main() {
	cfg := &Config{"localhost", 8080, false}

	if v, ok := getField(cfg, "Host"); ok { fmt.Println("Host:", v) }
	setField(cfg, "Port", 9090)
	setField(cfg, "Debug", true)
	fmt.Printf("%+v\n", *cfg)
}
```

### Q239. `go generate` — code generation pattern.
```go
// types.go
package enums

//go:generate go run gen.go

// This demonstrates the pattern:
// 1. Define a type
// 2. Mark with //go:generate
// 3. Run: go generate ./...
// 4. Generator creates String() methods, marshalers, etc.

type Status int

const (
	StatusPending Status = iota
	StatusActive
	StatusInactive
	StatusDeleted
)

// Generated code would look like this (normally in status_string.go):
var statusNames = map[Status]string{
	StatusPending:  "pending",
	StatusActive:   "active",
	StatusInactive: "inactive",
	StatusDeleted:  "deleted",
}

func (s Status) String() string {
	if name, ok := statusNames[s]; ok { return name }
	return fmt.Sprintf("Status(%d)", int(s))
}
```

### Q240. Method generation with reflection.
```go
package main

import (
	"fmt"
	"reflect"
	"strings"
)

func callMethod(obj interface{}, method string, args ...interface{}) []interface{} {
	v := reflect.ValueOf(obj)
	m := v.MethodByName(method)
	if !m.IsValid() { return nil }

	in := make([]reflect.Value, len(args))
	for i, arg := range args { in[i] = reflect.ValueOf(arg) }

	results := m.Call(in)
	out := make([]interface{}, len(results))
	for i, r := range results { out[i] = r.Interface() }
	return out
}

type StringProcessor struct{}

func (s StringProcessor) Upper(str string) string  { return strings.ToUpper(str) }
func (s StringProcessor) Repeat(str string, n int) string { return strings.Repeat(str, n) }

func main() {
	sp := StringProcessor{}
	result := callMethod(sp, "Upper", "hello")
	fmt.Println(result[0])

	result2 := callMethod(sp, "Repeat", "go ", 3)
	fmt.Println(result2[0])
}
```

### Q241. Custom tags with reflection.
```go
package main

import (
	"fmt"
	"reflect"
	"strings"
)

func mapFromStruct(v interface{}, tagName string) map[string]interface{} {
	result := make(map[string]interface{})
	t := reflect.TypeOf(v)
	val := reflect.ValueOf(v)

	for i := 0; i < t.NumField(); i++ {
		field := t.Field(i)
		tag := field.Tag.Get(tagName)
		if tag == "" || tag == "-" { continue }
		name := strings.Split(tag, ",")[0]
		result[name] = val.Field(i).Interface()
	}
	return result
}

type Product struct {
	ID       int     `db:"id"`
	Name     string  `db:"product_name"`
	Price    float64 `db:"price"`
	Internal string  `db:"-"`
}

func main() {
	p := Product{ID: 1, Name: "Widget", Price: 9.99, Internal: "secret"}
	m := mapFromStruct(p, "db")
	fmt.Println(m)
	// map[id:1 price:9.99 product_name:Widget]
}
```

---

## TOPIC 36: `bufio`, `bytes`, `strings` Deep Dive (Q242–Q247)

### Q242. Custom `bufio.Scanner` split function.
```go
package main

import (
	"bufio"
	"bytes"
	"fmt"
)

// Split on comma
func scanComma(data []byte, atEOF bool) (advance int, token []byte, err error) {
	if atEOF && len(data) == 0 { return 0, nil, nil }
	if i := bytes.IndexByte(data, ','); i >= 0 {
		return i + 1, bytes.TrimSpace(data[:i]), nil
	}
	if atEOF { return len(data), bytes.TrimSpace(data), nil }
	return 0, nil, nil
}

func main() {
	input := "apple, banana, cherry, date, elderberry"
	scanner := bufio.NewScanner(bytes.NewReader([]byte(input)))
	scanner.Split(scanComma)

	for scanner.Scan() {
		fmt.Println("token:", scanner.Text())
	}
}
```

### Q243. `bytes` package — efficient byte operations.
```go
package main

import (
	"bytes"
	"fmt"
)

func main() {
	data := []byte("Hello, World! Hello, Go!")

	fmt.Println(bytes.Contains(data, []byte("Go")))
	fmt.Println(bytes.Count(data, []byte("Hello")))
	fmt.Println(string(bytes.ToUpper(data)))
	fmt.Println(string(bytes.Replace(data, []byte("Hello"), []byte("Hi"), -1)))
	fmt.Println(bytes.Split(data, []byte(",")))

	var buf bytes.Buffer
	for i := 0; i < 5; i++ { fmt.Fprintf(&buf, "line %d\n", i) }
	fmt.Print(buf.String())
}
```

### Q244. String interning pattern.
```go
package main

import (
	"fmt"
	"sync"
)

type Interner struct {
	mu   sync.Mutex
	pool map[string]string
}

func NewInterner() *Interner { return &Interner{pool: make(map[string]string)} }

func (in *Interner) Intern(s string) string {
	in.mu.Lock()
	defer in.mu.Unlock()
	if v, ok := in.pool[s]; ok { return v }
	in.pool[s] = s
	return s
}

func main() {
	interner := NewInterner()

	// All "status:active" strings share the same backing memory
	s1 := interner.Intern("status:active")
	s2 := interner.Intern("status:active")
	s3 := interner.Intern("status:inactive")

	fmt.Println(s1 == s2) // true, same value
	fmt.Println(s2 == s3) // false

	fmt.Printf("pool size: %d\n", len(interner.pool))
}
```

### Q245. Reader/Writer transformation chain.
```go
package main

import (
	"bytes"
	"compress/gzip"
	"encoding/base64"
	"fmt"
	"io"
)

func compress(data []byte) ([]byte, error) {
	var buf bytes.Buffer
	w := gzip.NewWriter(&buf)
	if _, err := w.Write(data); err != nil { return nil, err }
	if err := w.Close(); err != nil { return nil, err }
	return buf.Bytes(), nil
}

func decompress(data []byte) ([]byte, error) {
	r, err := gzip.NewReader(bytes.NewReader(data))
	if err != nil { return nil, err }
	defer r.Close()
	return io.ReadAll(r)
}

func main() {
	original := []byte("Hello Go! " + string(make([]byte, 200)))

	compressed, _ := compress(original)
	encoded := base64.StdEncoding.EncodeToString(compressed)

	fmt.Printf("original: %d bytes\n", len(original))
	fmt.Printf("compressed+base64: %d bytes\n", len(encoded))

	decoded, _ := base64.StdEncoding.DecodeString(encoded)
	restored, _ := decompress(decoded)
	fmt.Printf("restored: %d bytes, match: %v\n", len(restored), string(restored[:10]) == "Hello Go!")
}
```

### Q246. `text/scanner` for lexing.
```go
package main

import (
	"fmt"
	"strings"
	"text/scanner"
)

type Token struct{ Type, Value string }

func tokenize(input string) []Token {
	var s scanner.Scanner
	s.Init(strings.NewReader(input))
	s.Mode = scanner.ScanIdents | scanner.ScanInts | scanner.ScanStrings

	var tokens []Token
	for tok := s.Scan(); tok != scanner.EOF; tok = s.Scan() {
		tokens = append(tokens, Token{scanner.TokenString(tok), s.TokenText()})
	}
	return tokens
}

func main() {
	input := `name = "Alice"; age = 25; active = true`
	tokens := tokenize(input)
	for _, t := range tokens {
		fmt.Printf("%-12s %s\n", t.Type, t.Value)
	}
}
```

### Q247. Multi-line string processing.
```go
package main

import (
	"bufio"
	"fmt"
	"sort"
	"strings"
)

type LineStats struct {
	Total   int
	Blank   int
	Comment int
	Code    int
}

func analyzeCode(code string) LineStats {
	var stats LineStats
	scanner := bufio.NewScanner(strings.NewReader(code))
	for scanner.Scan() {
		line := strings.TrimSpace(scanner.Text())
		stats.Total++
		switch {
		case line == "":
			stats.Blank++
		case strings.HasPrefix(line, "//") || strings.HasPrefix(line, "#"):
			stats.Comment++
		default:
			stats.Code++
		}
	}
	return stats
}

func wordFrequency(text string) []struct{ Word string; Count int } {
	freq := make(map[string]int)
	for _, w := range strings.Fields(strings.ToLower(text)) {
		w = strings.Trim(w, ".,!?;:")
		if w != "" { freq[w]++ }
	}
	var result []struct{ Word string; Count int }
	for w, c := range freq { result = append(result, struct{ Word string; Count int }{w, c}) }
	sort.Slice(result, func(i, j int) bool { return result[i].Count > result[j].Count })
	return result
}

func main() {
	code := `// Package main
package main

import "fmt"

// main entry point
func main() {
    fmt.Println("Hello!")
}`
	stats := analyzeCode(code)
	fmt.Printf("%+v\n", stats)

	top := wordFrequency("the quick brown fox jumps over the lazy dog the fox")[:3]
	for _, w := range top { fmt.Printf("%s: %d\n", w.Word, w.Count) }
}
```

---

## TOPIC 37: `os/signal` and System Interop (Q248–Q252)

### Q248. Graceful shutdown on SIGINT/SIGTERM.
```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"sync"
	"syscall"
	"time"
)

type Application struct {
	server *http.Server
	wg     sync.WaitGroup
}

func (a *Application) Start() {
	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		a.wg.Add(1)
		defer a.wg.Done()
		time.Sleep(500 * time.Millisecond)
		fmt.Fprintln(w, "OK")
	})
	a.server = &http.Server{Addr: ":8080", Handler: mux}

	go func() {
		fmt.Println("server started")
		if err := a.server.ListenAndServe(); err != http.ErrServerClosed { panic(err) }
	}()
}

func (a *Application) Shutdown() {
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	a.server.Shutdown(ctx)
	a.wg.Wait()
	fmt.Println("all requests completed")
}

func main() {
	app := &Application{}
	app.Start()

	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit
	fmt.Println("\nshutdown signal received")
	app.Shutdown()
}
```

### Q249. Signal handling with cleanup.
```go
package main

import (
	"fmt"
	"os"
	"os/signal"
	"syscall"
)

type Cleanup func()

var cleanupFns []Cleanup

func registerCleanup(fn Cleanup) { cleanupFns = append(cleanupFns, fn) }

func runCleanup() {
	for i := len(cleanupFns) - 1; i >= 0; i-- { cleanupFns[i]() }
}

func main() {
	registerCleanup(func() { fmt.Println("closing database connection") })
	registerCleanup(func() { fmt.Println("flushing cache") })
	registerCleanup(func() { fmt.Println("releasing file locks") })

	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)

	fmt.Println("running... press Ctrl+C to stop")
	<-sigChan
	fmt.Println("\nshutting down...")
	runCleanup()
	fmt.Println("done")
}
```

### Q250. Run external process and capture output.
```go
package main

import (
	"bytes"
	"context"
	"fmt"
	"os/exec"
	"time"
)

func runWithTimeout(ctx context.Context, name string, args ...string) (string, string, error) {
	cmd := exec.CommandContext(ctx, name, args...)

	var stdout, stderr bytes.Buffer
	cmd.Stdout = &stdout
	cmd.Stderr = &stderr

	err := cmd.Run()
	return stdout.String(), stderr.String(), err
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	stdout, stderr, err := runWithTimeout(ctx, "go", "version")
	fmt.Printf("stdout: %s\nstderr: %s\nerr: %v\n", stdout, stderr, err)

	// Run shell pipeline equivalent
	cmd := exec.Command("sh", "-c", "echo hello | tr 'a-z' 'A-Z'")
	out, _ := cmd.Output()
	fmt.Println(string(out))
}
```

### Q251. Environment variable management.
```go
package main

import (
	"fmt"
	"os"
	"strings"
)

func getEnvOrDefault(key, defaultVal string) string {
	if v := os.Getenv(key); v != "" { return v }
	return defaultVal
}

func mustGetEnv(key string) string {
	v := os.Getenv(key)
	if v == "" { panic(fmt.Sprintf("required env var %s is not set", key)) }
	return v
}

func getAllEnv() map[string]string {
	env := make(map[string]string)
	for _, e := range os.Environ() {
		parts := strings.SplitN(e, "=", 2)
		if len(parts) == 2 { env[parts[0]] = parts[1] }
	}
	return env
}

func main() {
	os.Setenv("DB_HOST", "localhost")
	os.Setenv("DB_PORT", "5432")

	fmt.Println("DB_HOST:", getEnvOrDefault("DB_HOST", "127.0.0.1"))
	fmt.Println("DB_NAME:", getEnvOrDefault("DB_NAME", "mydb"))

	env := getAllEnv()
	fmt.Printf("total env vars: %d\n", len(env))
}
```

### Q252. File locking.
```go
package main

import (
	"fmt"
	"os"
	"syscall"
)

type FileLock struct{ f *os.File }

func AcquireLock(path string) (*FileLock, error) {
	f, err := os.OpenFile(path, os.O_CREATE|os.O_WRONLY, 0644)
	if err != nil { return nil, err }

	err = syscall.Flock(int(f.Fd()), syscall.LOCK_EX|syscall.LOCK_NB)
	if err != nil {
		f.Close()
		return nil, fmt.Errorf("lock held by another process: %w", err)
	}
	fmt.Fprintf(f, "%d\n", os.Getpid())
	return &FileLock{f}, nil
}

func (l *FileLock) Release() {
	syscall.Flock(int(l.f.Fd()), syscall.LOCK_UN)
	l.f.Close()
	os.Remove(l.f.Name())
}

func main() {
	lock, err := AcquireLock("/tmp/myapp.lock")
	if err != nil { fmt.Println("error:", err); return }
	defer lock.Release()

	fmt.Println("lock acquired, doing work...")
	fmt.Println("work done")
}
```

---

## TOPIC 38: Go Modules Advanced (Q253–Q257)

### Q253. Multi-module workspace (Go 1.18+).
```
# go.work setup
go work init ./moduleA ./moduleB

# go.work file:
go 1.21

use ./moduleA
use ./moduleB

# This lets both modules reference each other
# without publishing to a registry — perfect for monorepos
```

### Q254. Module versioning and semver.
```go
// v1/math.go — initial API
package math
func Add(a, b int) int { return a + b }

// v2/math.go — breaking change = major version bump
// Module path in go.mod: module example.com/mymath/v2
package math
func Add(a, b, c int) int { return a + b + c } // changed signature

// Importing v2:
// import "example.com/mymath/v2"
// math.Add(1, 2, 3) — 3 args now

// Semantic versioning rules:
// PATCH: bug fixes (v1.0.1)
// MINOR: new features, backward compatible (v1.1.0)
// MAJOR: breaking changes (v2.0.0)
```

### Q255. Replace directive in go.mod.
```
# go.mod
module myapp

go 1.21

require (
    github.com/external/lib v1.2.3
    github.com/my/forked-lib v0.0.0-00010101000000-000000000000
)

replace (
    # Use local development version
    github.com/external/lib => ../local-lib

    # Use a fork
    github.com/my/forked-lib => github.com/my-user/forked-lib v1.3.0
)

# Commands:
# go mod download
# go mod tidy
# go mod verify
# go mod graph
```

### Q256. Private module configuration.
```bash
# Set private module prefix (skip proxy for these)
go env -w GONOSUMCHECK=corp.example.com/*
go env -w GOFLAGS=-mod=vendor

# Configure for private GitLab/GitHub Enterprise
go env -w GOPROXY=direct
go env -w GONOSUMCHECK=your.private.domain/*
go env -w GONOPROXY=your.private.domain/*

# ~/.gitconfig for private repos
# [url "git@github.com:"]
#   insteadOf = https://github.com/
```

### Q257. Dependency injection container.
```go
package main

import (
	"fmt"
	"reflect"
)

type Container struct {
	providers map[reflect.Type]interface{}
}

func NewContainer() *Container { return &Container{providers: make(map[reflect.Type]interface{})} }

func Register[T any](c *Container, factory func() T) {
	var zero T
	t := reflect.TypeOf(&zero).Elem()
	c.providers[t] = factory
}

func Resolve[T any](c *Container) T {
	var zero T
	t := reflect.TypeOf(&zero).Elem()
	if factory, ok := c.providers[t]; ok {
		return factory.(func() T)()
	}
	return zero
}

type Database struct{ DSN string }
type UserService struct{ db *Database }

func (u *UserService) GetUser(id int) string { return fmt.Sprintf("user from %s", u.db.DSN) }

func main() {
	c := NewContainer()

	Register(c, func() *Database { return &Database{DSN: "postgres://localhost/app"} })
	Register(c, func() *UserService { return &UserService{db: Resolve[*Database](c)} })

	svc := Resolve[*UserService](c)
	fmt.Println(svc.GetUser(1))
}
```

---

## TOPIC 39: Miscellaneous Useful Patterns (Q258–Q270)

### Q258. Functional options with generics.
```go
package main

import "fmt"

type Options[T any] func(*T)

type HTTPConfig struct {
	Timeout     int
	MaxRetries  int
	BaseURL     string
	BearerToken string
}

func WithTimeout(t int) Options[HTTPConfig]      { return func(c *HTTPConfig) { c.Timeout = t } }
func WithMaxRetries(n int) Options[HTTPConfig]   { return func(c *HTTPConfig) { c.MaxRetries = n } }
func WithBaseURL(url string) Options[HTTPConfig] { return func(c *HTTPConfig) { c.BaseURL = url } }

func NewHTTPConfig(opts ...Options[HTTPConfig]) *HTTPConfig {
	cfg := &HTTPConfig{Timeout: 30, MaxRetries: 3}
	for _, o := range opts { o(cfg) }
	return cfg
}

func main() {
	cfg := NewHTTPConfig(
		WithTimeout(10),
		WithMaxRetries(5),
		WithBaseURL("https://api.example.com"),
	)
	fmt.Printf("%+v\n", *cfg)
}
```

### Q259. Lazy initialization.
```go
package main

import (
	"fmt"
	"sync"
)

type LazyValue[T any] struct {
	once  sync.Once
	value T
	init  func() T
}

func Lazy[T any](init func() T) *LazyValue[T] { return &LazyValue[T]{init: init} }

func (l *LazyValue[T]) Get() T {
	l.once.Do(func() {
		fmt.Println("initializing...")
		l.value = l.init()
	})
	return l.value
}

func main() {
	expensive := Lazy(func() int {
		// expensive computation
		sum := 0
		for i := 0; i < 1_000_000; i++ { sum += i }
		return sum
	})

	// Only computed on first access
	fmt.Println(expensive.Get())
	fmt.Println(expensive.Get()) // cached, no recomputation
}
```

### Q260. Option type (like Rust's Option).
```go
package main

import "fmt"

type Option[T any] struct {
	value *T
}

func Some[T any](v T) Option[T] { return Option[T]{&v} }
func None[T any]() Option[T]    { return Option[T]{} }

func (o Option[T]) IsSome() bool    { return o.value != nil }
func (o Option[T]) Unwrap() T       { return *o.value }
func (o Option[T]) UnwrapOr(def T) T { if o.IsSome() { return *o.value }; return def }

func divide(a, b float64) Option[float64] {
	if b == 0 { return None[float64]() }
	return Some(a / b)
}

func main() {
	r := divide(10, 3)
	fmt.Println(r.IsSome(), r.Unwrap())

	r2 := divide(10, 0)
	fmt.Println(r2.IsSome(), r2.UnwrapOr(-1))
}
```

### Q261. Result type (like Rust's Result).
```go
package main

import "fmt"

type Result[T any] struct {
	value T
	err   error
}

func Ok[T any](v T) Result[T]       { return Result[T]{value: v} }
func Err[T any](e error) Result[T]  { return Result[T]{err: e} }

func (r Result[T]) IsOk() bool      { return r.err == nil }
func (r Result[T]) Unwrap() T       { return r.value }
func (r Result[T]) Error() error    { return r.err }
func (r Result[T]) UnwrapOr(def T) T { if r.IsOk() { return r.value }; return def }

func parseAge(s string) Result[int] {
	if s == "" { return Err[int](fmt.Errorf("empty string")) }
	var n int
	if _, err := fmt.Sscanf(s, "%d", &n); err != nil { return Err[int](err) }
	if n < 0 || n > 150 { return Err[int](fmt.Errorf("age out of range: %d", n)) }
	return Ok(n)
}

func main() {
	for _, input := range []string{"25", "-1", "abc", ""} {
		r := parseAge(input)
		if r.IsOk() { fmt.Printf("age: %d\n", r.Unwrap()) } else { fmt.Printf("error: %v\n", r.Error()) }
	}
}
```

### Q262. Trie data structure.
```go
package main

import "fmt"

type TrieNode struct {
	children map[rune]*TrieNode
	isEnd    bool
}

type Trie struct{ root *TrieNode }

func NewTrie() *Trie { return &Trie{root: &TrieNode{children: make(map[rune]*TrieNode)}} }

func (t *Trie) Insert(word string) {
	node := t.root
	for _, ch := range word {
		if _, ok := node.children[ch]; !ok { node.children[ch] = &TrieNode{children: make(map[rune]*TrieNode)} }
		node = node.children[ch]
	}
	node.isEnd = true
}

func (t *Trie) Search(word string) bool {
	node := t.root
	for _, ch := range word {
		if _, ok := node.children[ch]; !ok { return false }
		node = node.children[ch]
	}
	return node.isEnd
}

func (t *Trie) StartsWith(prefix string) bool {
	node := t.root
	for _, ch := range prefix {
		if _, ok := node.children[ch]; !ok { return false }
		node = node.children[ch]
	}
	return true
}

func main() {
	trie := NewTrie()
	for _, w := range []string{"apple", "app", "application", "apply", "banana"} { trie.Insert(w) }
	fmt.Println(trie.Search("app"))         // true
	fmt.Println(trie.Search("appl"))        // false
	fmt.Println(trie.StartsWith("appl"))    // true
	fmt.Println(trie.StartsWith("ban"))     // true
	fmt.Println(trie.StartsWith("cat"))     // false
}
```

### Q263. LRU cache.
```go
package main

import (
	"container/list"
	"fmt"
)

type LRUCache[K comparable, V any] struct {
	cap   int
	list  *list.List
	items map[K]*list.Element
}

type entry[K comparable, V any] struct{ key K; val V }

func NewLRU[K comparable, V any](cap int) *LRUCache[K, V] {
	return &LRUCache[K, V]{cap: cap, list: list.New(), items: make(map[K]*list.Element)}
}

func (c *LRUCache[K, V]) Get(key K) (V, bool) {
	if el, ok := c.items[key]; ok {
		c.list.MoveToFront(el)
		return el.Value.(*entry[K, V]).val, true
	}
	var zero V
	return zero, false
}

func (c *LRUCache[K, V]) Put(key K, val V) {
	if el, ok := c.items[key]; ok {
		c.list.MoveToFront(el)
		el.Value.(*entry[K, V]).val = val
		return
	}
	if c.list.Len() == c.cap {
		back := c.list.Back()
		c.list.Remove(back)
		delete(c.items, back.Value.(*entry[K, V]).key)
	}
	el := c.list.PushFront(&entry[K, V]{key, val})
	c.items[key] = el
}

func main() {
	cache := NewLRU[int, string](3)
	cache.Put(1, "one"); cache.Put(2, "two"); cache.Put(3, "three")
	cache.Get(1)         // access 1, making 2 LRU
	cache.Put(4, "four") // evicts 2
	if _, ok := cache.Get(2); !ok { fmt.Println("2 was evicted") }
	if v, ok := cache.Get(1); ok { fmt.Println("1:", v) }
}
```

### Q264. Bloom filter.
```go
package main

import (
	"fmt"
	"hash/fnv"
)

type BloomFilter struct {
	bits    []bool
	size    uint
	hashes  int
}

func NewBloomFilter(size uint, hashes int) *BloomFilter {
	return &BloomFilter{bits: make([]bool, size), size: size, hashes: hashes}
}

func (bf *BloomFilter) hash(item string, seed uint) uint {
	h := fnv.New64a()
	h.Write([]byte(fmt.Sprintf("%d:%s", seed, item)))
	return uint(h.Sum64()) % bf.size
}

func (bf *BloomFilter) Add(item string) {
	for i := 0; i < bf.hashes; i++ { bf.bits[bf.hash(item, uint(i))] = true }
}

func (bf *BloomFilter) MayContain(item string) bool {
	for i := 0; i < bf.hashes; i++ { if !bf.bits[bf.hash(item, uint(i))] { return false } }
	return true
}

func main() {
	bf := NewBloomFilter(1000, 3)
	words := []string{"apple", "banana", "cherry", "date"}
	for _, w := range words { bf.Add(w) }

	for _, w := range []string{"apple", "grape", "banana", "mango"} {
		fmt.Printf("%-10s: %v\n", w, bf.MayContain(w))
	}
}
```

### Q265. Expression evaluator.
```go
package main

import (
	"fmt"
	"strconv"
	"strings"
)

func evaluate(expr string) (float64, error) {
	expr = strings.TrimSpace(expr)
	for _, op := range []string{"+", "-"} {
		if i := strings.LastIndex(expr, op); i > 0 {
			left, err1 := evaluate(expr[:i])
			right, err2 := evaluate(expr[i+1:])
			if err1 != nil || err2 != nil { continue }
			if op == "+" { return left + right, nil }
			return left - right, nil
		}
	}
	for _, op := range []string{"*", "/"} {
		if i := strings.LastIndex(expr, op); i > 0 {
			left, err1 := evaluate(expr[:i])
			right, err2 := evaluate(expr[i+1:])
			if err1 != nil || err2 != nil { continue }
			if op == "/" { if right == 0 { return 0, fmt.Errorf("div by zero") }; return left / right, nil }
			return left * right, nil
		}
	}
	return strconv.ParseFloat(expr, 64)
}

func main() {
	exprs := []string{"2+3", "10-4", "3*4", "10/2", "2+3*4"}
	for _, e := range exprs {
		r, err := evaluate(e)
		fmt.Printf("%-12s = %.1f (err=%v)\n", e, r, err)
	}
}
```

### Q266. State machine.
```go
package main

import (
	"fmt"
)

type State string
type Event string

const (
	StateIdle    State = "idle"
	StatePending State = "pending"
	StateActive  State = "active"
	StateClosed  State = "closed"

	EventSubmit   Event = "submit"
	EventActivate Event = "activate"
	EventClose    Event = "close"
	EventReset    Event = "reset"
)

type StateMachine struct {
	current     State
	transitions map[State]map[Event]State
	handlers    map[State]func()
}

func NewSM(initial State) *StateMachine {
	return &StateMachine{
		current:     initial,
		transitions: make(map[State]map[Event]State),
		handlers:    make(map[State]func()),
	}
}

func (sm *StateMachine) AddTransition(from State, event Event, to State) {
	if sm.transitions[from] == nil { sm.transitions[from] = make(map[Event]State) }
	sm.transitions[from][event] = to
}

func (sm *StateMachine) On(state State, fn func()) { sm.handlers[state] = fn }

func (sm *StateMachine) Trigger(event Event) error {
	next, ok := sm.transitions[sm.current][event]
	if !ok { return fmt.Errorf("no transition from %s on %s", sm.current, event) }
	sm.current = next
	if fn, ok := sm.handlers[next]; ok { fn() }
	return nil
}

func main() {
	sm := NewSM(StateIdle)
	sm.AddTransition(StateIdle, EventSubmit, StatePending)
	sm.AddTransition(StatePending, EventActivate, StateActive)
	sm.AddTransition(StateActive, EventClose, StateClosed)
	sm.AddTransition(StateClosed, EventReset, StateIdle)

	sm.On(StateActive, func() { fmt.Println("  ▶ order is now active!") })
	sm.On(StateClosed, func() { fmt.Println("  ✓ order closed") })

	events := []Event{EventSubmit, EventActivate, EventClose, EventReset}
	for _, e := range events {
		err := sm.Trigger(e)
		fmt.Printf("event=%s state=%s err=%v\n", e, sm.current, err)
	}
}
```

### Q267. Merkle tree for data integrity.
```go
package main

import (
	"crypto/sha256"
	"encoding/hex"
	"fmt"
)

func hashData(data string) string {
	h := sha256.Sum256([]byte(data))
	return hex.EncodeToString(h[:8]) // short for display
}

func hashPair(left, right string) string {
	h := sha256.Sum256([]byte(left + right))
	return hex.EncodeToString(h[:8])
}

func buildMerkle(data []string) string {
	if len(data) == 0 { return "" }
	hashes := make([]string, len(data))
	for i, d := range data { hashes[i] = hashData(d) }

	for len(hashes) > 1 {
		if len(hashes)%2 != 0 { hashes = append(hashes, hashes[len(hashes)-1]) }
		next := make([]string, len(hashes)/2)
		for i := 0; i < len(hashes); i += 2 { next[i/2] = hashPair(hashes[i], hashes[i+1]) }
		hashes = next
	}
	return hashes[0]
}

func main() {
	transactions := []string{"tx1: Alice→Bob $50", "tx2: Bob→Charlie $30", "tx3: Charlie→Alice $20", "tx4: Alice→Dave $10"}
	root := buildMerkle(transactions)
	fmt.Println("Merkle root:", root)

	// Tamper with one transaction
	transactions[1] = "tx2: Bob→Charlie $3000 (TAMPERED)"
	newRoot := buildMerkle(transactions)
	fmt.Println("After tamper:", newRoot)
	fmt.Println("Integrity check:", root == newRoot)
}
```

### Q268. Distributed ID generator (Snowflake-like).
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

const (
	epoch        = int64(1700000000000) // custom epoch (ms)
	workerBits   = 10
	sequenceBits = 12
	maxWorker    = -1 ^ (-1 << workerBits)
	maxSequence  = -1 ^ (-1 << sequenceBits)
)

type IDGenerator struct {
	mu       sync.Mutex
	workerID int64
	sequence int64
	lastMS   int64
}

func NewIDGenerator(workerID int64) *IDGenerator { return &IDGenerator{workerID: workerID & maxWorker} }

func (g *IDGenerator) Next() int64 {
	g.mu.Lock()
	defer g.mu.Unlock()

	now := time.Now().UnixMilli() - epoch
	if now == g.lastMS {
		g.sequence = (g.sequence + 1) & maxSequence
		if g.sequence == 0 {
			for now <= g.lastMS { now = time.Now().UnixMilli() - epoch }
		}
	} else {
		g.sequence = 0
	}
	g.lastMS = now
	return (now << (workerBits + sequenceBits)) | (g.workerID << sequenceBits) | g.sequence
}

func main() {
	gen := NewIDGenerator(1)
	for i := 0; i < 5; i++ { fmt.Println(gen.Next()) }
}
```

### Q269. Connection pool pattern.
```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

type Connection struct{ ID int; CreatedAt time.Time }
func (c *Connection) Close() { fmt.Printf("closing conn %d\n", c.ID) }

type ConnPool struct {
	mu       sync.Mutex
	idle     []*Connection
	active   int
	maxOpen  int
	counter  int
	waiters  []chan *Connection
}

func NewConnPool(max int) *ConnPool { return &ConnPool{maxOpen: max} }

func (p *ConnPool) Get() (*Connection, error) {
	p.mu.Lock()
	if len(p.idle) > 0 {
		conn := p.idle[0]; p.idle = p.idle[1:]; p.active++; p.mu.Unlock(); return conn, nil
	}
	if p.active < p.maxOpen {
		p.counter++; conn := &Connection{p.counter, time.Now()}; p.active++; p.mu.Unlock(); return conn, nil
	}
	ch := make(chan *Connection, 1); p.waiters = append(p.waiters, ch); p.mu.Unlock()
	select {
	case conn := <-ch: return conn, nil
	case <-time.After(3 * time.Second): return nil, errors.New("pool timeout")
	}
}

func (p *ConnPool) Put(conn *Connection) {
	p.mu.Lock(); defer p.mu.Unlock()
	if len(p.waiters) > 0 { p.waiters[0] <- conn; p.waiters = p.waiters[1:]; return }
	p.idle = append(p.idle, conn); p.active--
}

func main() {
	pool := NewConnPool(3)
	var wg sync.WaitGroup
	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			conn, err := pool.Get()
			if err != nil { fmt.Println("error:", err); return }
			fmt.Printf("worker %d using conn %d\n", id, conn.ID)
			time.Sleep(100 * time.Millisecond)
			pool.Put(conn)
		}(i)
	}
	wg.Wait()
}
```

### Q270. Generic pipeline with error handling.
```go
package main

import (
	"context"
	"fmt"
)

type StepFn[T any] func(context.Context, T) (T, error)

func Pipeline[T any](ctx context.Context, input T, steps ...StepFn[T]) (T, error) {
	current := input
	for _, step := range steps {
		var err error
		current, err = step(ctx, current)
		if err != nil { return current, err }
		select {
		case <-ctx.Done(): return current, ctx.Err()
		default:
		}
	}
	return current, nil
}

func main() {
	ctx := context.Background()

	double := func(ctx context.Context, n int) (int, error) { return n * 2, nil }
	addTen := func(ctx context.Context, n int) (int, error) { return n + 10, nil }
	validate := func(ctx context.Context, n int) (int, error) {
		if n > 100 { return n, fmt.Errorf("value %d exceeds limit 100", n) }
		return n, nil
	}

	result, err := Pipeline(ctx, 20, double, addTen, validate)
	fmt.Println(result, err) // 50 <nil>

	result2, err2 := Pipeline(ctx, 50, double, addTen, validate)
	fmt.Println(result2, err2) // 110 error: value 110 exceeds limit 100
}
```

---

## TOPIC 40: Final Projects & Capstone Problems (Q271–Q300)

### Q271. Build a key-value store.
```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
	"sync"
)

type KVStore struct {
	mu   sync.RWMutex
	data map[string]string
	path string
}

func NewKVStore(path string) *KVStore {
	kv := &KVStore{data: make(map[string]string), path: path}
	kv.load()
	return kv
}

func (kv *KVStore) Set(k, v string) { kv.mu.Lock(); defer kv.mu.Unlock(); kv.data[k] = v; kv.save() }
func (kv *KVStore) Get(k string) (string, bool) { kv.mu.RLock(); defer kv.mu.RUnlock(); v, ok := kv.data[k]; return v, ok }
func (kv *KVStore) Delete(k string) { kv.mu.Lock(); defer kv.mu.Unlock(); delete(kv.data, k); kv.save() }

func (kv *KVStore) save() {
	data, _ := json.Marshal(kv.data)
	os.WriteFile(kv.path, data, 0644)
}

func (kv *KVStore) load() {
	data, err := os.ReadFile(kv.path)
	if err != nil { return }
	json.Unmarshal(data, &kv.data)
}

func main() {
	kv := NewKVStore("/tmp/kv.json")
	kv.Set("name", "Alice")
	kv.Set("lang", "Go")
	v, _ := kv.Get("name")
	fmt.Println("name:", v)
	kv.Delete("lang")
	_, ok := kv.Get("lang")
	fmt.Println("lang exists:", ok)
	os.Remove("/tmp/kv.json")
}
```

### Q272. Build a simple HTTP router.
```go
package main

import (
	"fmt"
	"net/http"
	"strings"
)

type Router struct {
	routes map[string]map[string]http.HandlerFunc // method -> pattern -> handler
}

func NewRouter() *Router { return &Router{routes: make(map[string]map[string]http.HandlerFunc)} }

func (r *Router) Handle(method, pattern string, handler http.HandlerFunc) {
	if r.routes[method] == nil { r.routes[method] = make(map[string]http.HandlerFunc) }
	r.routes[method][pattern] = handler
}

func (r *Router) ServeHTTP(w http.ResponseWriter, req *http.Request) {
	handlers := r.routes[req.Method]
	if handlers == nil { http.NotFound(w, req); return }

	// Exact match
	if h, ok := handlers[req.URL.Path]; ok { h(w, req); return }

	// Pattern match with path params
	for pattern, h := range handlers {
		if params, ok := matchPath(pattern, req.URL.Path); ok {
			for k, v := range params {
				req.Header.Set("X-Param-"+k, v) // simple param passing
			}
			h(w, req)
			return
		}
	}
	http.NotFound(w, req)
}

func matchPath(pattern, path string) (map[string]string, bool) {
	pp, rp := strings.Split(pattern, "/"), strings.Split(path, "/")
	if len(pp) != len(rp) { return nil, false }
	params := make(map[string]string)
	for i, seg := range pp {
		if strings.HasPrefix(seg, ":") { params[seg[1:]] = rp[i] } else if seg != rp[i] { return nil, false }
	}
	return params, true
}

func main() {
	r := NewRouter()
	r.Handle("GET", "/", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintln(w, "home") })
	r.Handle("GET", "/users/:id", func(w http.ResponseWriter, r *http.Request) {
		id := r.Header.Get("X-Param-id")
		fmt.Fprintf(w, "user: %s\n", id)
	})
	r.Handle("POST", "/users", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintln(w, "created") })
	fmt.Println("router server at :8080")
	http.ListenAndServe(":8080", r)
}
```

### Q273. Build a concurrent web crawler.
```go
package main

import (
	"fmt"
	"net/http"
	"net/url"
	"strings"
	"sync"

	"golang.org/x/net/html"
)

type Crawler struct {
	visited sync.Map
	results chan string
	wg      sync.WaitGroup
	sem     chan struct{}
}

func NewCrawler(concurrency int) *Crawler {
	return &Crawler{results: make(chan string, 100), sem: make(chan struct{}, concurrency)}
}

func (c *Crawler) Crawl(baseURL string) {
	c.wg.Add(1)
	go c.crawl(baseURL, baseURL)
	go func() { c.wg.Wait(); close(c.results) }()
}

func (c *Crawler) crawl(baseURL, targetURL string) {
	defer c.wg.Done()
	if _, loaded := c.visited.LoadOrStore(targetURL, true); loaded { return }

	c.sem <- struct{}{}
	defer func() { <-c.sem }()

	resp, err := http.Get(targetURL)
	if err != nil { return }
	defer resp.Body.Close()

	c.results <- targetURL

	links := extractLinks(resp, baseURL)
	for _, link := range links {
		c.wg.Add(1)
		go c.crawl(baseURL, link)
	}
}

func extractLinks(resp *http.Response, base string) []string {
	doc, err := html.Parse(resp.Body)
	if err != nil { return nil }
	baseURL, _ := url.Parse(base)
	var links []string
	var traverse func(*html.Node)
	traverse = func(n *html.Node) {
		if n.Type == html.ElementNode && n.Data == "a" {
			for _, attr := range n.Attr {
				if attr.Key == "href" {
					href, _ := url.Parse(attr.Val)
					abs := baseURL.ResolveReference(href)
					if strings.HasPrefix(abs.String(), base) { links = append(links, abs.String()) }
				}
			}
		}
		for c := n.FirstChild; c != nil; c = c.NextSibling { traverse(c) }
	}
	traverse(doc)
	return links
}

func main() {
	crawler := NewCrawler(5)
	crawler.Crawl("https://example.com")
	count := 0
	for url := range crawler.results {
		fmt.Println("crawled:", url)
		count++
		if count > 5 { break }
	}
}
```

### Q274. Build a simple grep tool.
```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"regexp"
	"strings"
)

type GrepOptions struct {
	Pattern     string
	CaseInsensitive bool
	LineNumbers bool
	Count       bool
	Invert      bool
}

func grep(filename string, opts GrepOptions) (int, error) {
	f, err := os.Open(filename)
	if err != nil { return 0, err }
	defer f.Close()

	pattern := opts.Pattern
	if opts.CaseInsensitive { pattern = "(?i)" + pattern }
	re, err := regexp.Compile(pattern)
	if err != nil { return 0, err }

	scanner := bufio.NewScanner(f)
	count := 0
	lineNum := 0

	for scanner.Scan() {
		lineNum++
		line := scanner.Text()
		match := re.MatchString(line)
		if opts.Invert { match = !match }
		if match {
			count++
			if !opts.Count {
				prefix := ""
				if opts.LineNumbers { prefix = fmt.Sprintf("%d:", lineNum) }
				highlighted := re.ReplaceAllStringFunc(line, func(s string) string { return "[" + strings.ToUpper(s) + "]" })
				fmt.Printf("%s%s\n", prefix, highlighted)
			}
		}
	}
	if opts.Count { fmt.Printf("%s: %d matches\n", filename, count) }
	return count, scanner.Err()
}

func main() {
	// Create test file
	os.WriteFile("/tmp/test.txt", []byte("Hello World\nGo is great\nhello gopher\nPython too"), 0644)
	defer os.Remove("/tmp/test.txt")

	fmt.Println("--- case insensitive ---")
	grep("/tmp/test.txt", GrepOptions{Pattern: "hello", CaseInsensitive: true, LineNumbers: true})

	fmt.Println("--- count only ---")
	grep("/tmp/test.txt", GrepOptions{Pattern: "go", CaseInsensitive: true, Count: true})
}
```

### Q275. Build a job queue system.
```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

type JobStatus string
const (
	JobPending   JobStatus = "pending"
	JobRunning   JobStatus = "running"
	JobCompleted JobStatus = "completed"
	JobFailed    JobStatus = "failed"
)

type Job struct {
	ID       int
	Name     string
	Status   JobStatus
	Fn       func() error
	Result   error
}

type JobQueue struct {
	mu       sync.Mutex
	jobs     map[int]*Job
	queue    chan *Job
	workers  int
	counter  int
}

func NewJobQueue(workers int) *JobQueue {
	jq := &JobQueue{jobs: make(map[int]*Job), queue: make(chan *Job, 100), workers: workers}
	for i := 0; i < workers; i++ { go jq.process() }
	return jq
}

func (jq *JobQueue) Submit(name string, fn func() error) int {
	jq.mu.Lock()
	jq.counter++
	job := &Job{ID: jq.counter, Name: name, Status: JobPending, Fn: fn}
	jq.jobs[job.ID] = job
	jq.mu.Unlock()
	jq.queue <- job
	return job.ID
}

func (jq *JobQueue) Status(id int) JobStatus {
	jq.mu.Lock(); defer jq.mu.Unlock()
	if job, ok := jq.jobs[id]; ok { return job.Status }
	return ""
}

func (jq *JobQueue) process() {
	for job := range jq.queue {
		jq.mu.Lock(); job.Status = JobRunning; jq.mu.Unlock()
		err := job.Fn()
		jq.mu.Lock()
		job.Result = err
		if err != nil { job.Status = JobFailed } else { job.Status = JobCompleted }
		jq.mu.Unlock()
	}
}

func main() {
	jq := NewJobQueue(3)
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	ids := make([]int, 5)
	for i := 0; i < 5; i++ {
		i := i
		ids[i] = jq.Submit(fmt.Sprintf("job-%d", i), func() error {
			time.Sleep(100 * time.Millisecond)
			fmt.Printf("  job %d completed\n", i)
			return nil
		})
	}

	ticker := time.NewTicker(200 * time.Millisecond)
	for {
		select {
		case <-ctx.Done(): fmt.Println("timeout"); return
		case <-ticker.C:
			allDone := true
			for _, id := range ids {
				s := jq.Status(id)
				if s != JobCompleted && s != JobFailed { allDone = false }
			}
			if allDone { fmt.Println("all jobs done"); return }
		}
	}
}
```

### Q276. Build a simple template engine.
```go
package main

import (
	"fmt"
	"regexp"
	"strings"
)

type TemplateEngine struct {
	varRe    *regexp.Regexp
	blockRe  *regexp.Regexp
}

func NewTemplateEngine() *TemplateEngine {
	return &TemplateEngine{
		varRe:   regexp.MustCompile(`\{\{(\w+)\}\}`),
		blockRe: regexp.MustCompile(`\{\{#each (\w+)\}\}([\s\S]*?)\{\{/each\}\}`),
	}
}

func (e *TemplateEngine) Render(tmpl string, data map[string]interface{}) string {
	// Process each blocks first
	result := e.blockRe.ReplaceAllStringFunc(tmpl, func(match string) string {
		groups := e.blockRe.FindStringSubmatch(match)
		key, inner := groups[1], groups[2]
		items, ok := data[key].([]string)
		if !ok { return "" }
		var out strings.Builder
		for _, item := range items {
			out.WriteString(strings.ReplaceAll(inner, "{{this}}", item))
		}
		return out.String()
	})

	// Process variables
	result = e.varRe.ReplaceAllStringFunc(result, func(match string) string {
		key := e.varRe.FindStringSubmatch(match)[1]
		if v, ok := data[key]; ok { return fmt.Sprintf("%v", v) }
		return ""
	})
	return result
}

func main() {
	eng := NewTemplateEngine()
	tmpl := `Hello, {{name}}!
You have {{count}} messages.

Your skills:
{{#each skills}}
- {{this}}
{{/each}}`

	result := eng.Render(tmpl, map[string]interface{}{
		"name":   "Alice",
		"count":  5,
		"skills": []string{"Go", "Kubernetes", "SQL"},
	})
	fmt.Println(result)
}
```

### Q277. Build a rate-limited API client.
```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"sync"
	"time"
)

type RateLimitedClient struct {
	client  *http.Client
	limiter <-chan time.Time
	mu      sync.Mutex
	calls   int
}

func NewRateLimitedClient(rps int) *RateLimitedClient {
	return &RateLimitedClient{
		client:  &http.Client{Timeout: 10 * time.Second},
		limiter: time.Tick(time.Second / time.Duration(rps)),
	}
}

func (c *RateLimitedClient) Get(ctx context.Context, url string) (map[string]interface{}, error) {
	select {
	case <-ctx.Done(): return nil, ctx.Err()
	case <-c.limiter:
	}
	c.mu.Lock(); c.calls++; callNum := c.calls; c.mu.Unlock()
	fmt.Printf("call #%d at %s\n", callNum, time.Now().Format("15:04:05.000"))

	req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
	resp, err := c.client.Do(req)
	if err != nil { return nil, err }
	defer resp.Body.Close()

	var result map[string]interface{}
	json.NewDecoder(resp.Body).Decode(&result)
	return result, nil
}

func main() {
	client := NewRateLimitedClient(2) // 2 requests per second
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	var wg sync.WaitGroup
	for i := 0; i < 4; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			_, err := client.Get(ctx, "https://httpbin.org/get")
			if err != nil { fmt.Println("error:", err) }
		}()
	}
	wg.Wait()
}
```

### Q278. Implement a pub/sub broker.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Broker struct {
	mu          sync.RWMutex
	subscribers map[string]map[int]chan interface{}
	counter     int
}

func NewBroker() *Broker { return &Broker{subscribers: make(map[string]map[int]chan interface{})} }

func (b *Broker) Subscribe(topic string, bufSize int) (int, <-chan interface{}) {
	b.mu.Lock(); defer b.mu.Unlock()
	b.counter++
	id := b.counter
	ch := make(chan interface{}, bufSize)
	if b.subscribers[topic] == nil { b.subscribers[topic] = make(map[int]chan interface{}) }
	b.subscribers[topic][id] = ch
	return id, ch
}

func (b *Broker) Unsubscribe(topic string, id int) {
	b.mu.Lock(); defer b.mu.Unlock()
	if subs, ok := b.subscribers[topic]; ok {
		if ch, ok := subs[id]; ok { close(ch); delete(subs, id) }
	}
}

func (b *Broker) Publish(topic string, msg interface{}) {
	b.mu.RLock(); defer b.mu.RUnlock()
	for _, ch := range b.subscribers[topic] {
		select { case ch <- msg: default: }
	}
}

func main() {
	broker := NewBroker()

	id1, ch1 := broker.Subscribe("news", 10)
	_, ch2 := broker.Subscribe("news", 10)

	var wg sync.WaitGroup
	for _, ch := range []<-chan interface{}{ch1, ch2} {
		ch := ch
		wg.Add(1)
		go func() {
			defer wg.Done()
			for msg := range ch { fmt.Println("received:", msg) }
		}()
	}

	broker.Publish("news", "Go 1.23 released!")
	broker.Publish("news", "New stdlib packages!")
	time.Sleep(100 * time.Millisecond)

	broker.Unsubscribe("news", id1)
	broker.Publish("news", "Only sub2 gets this")
	time.Sleep(100 * time.Millisecond)
	broker.Unsubscribe("news", 2)
	wg.Wait()
}
```

### Q279. Build a simple caching proxy.
```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"sync"
	"time"
)

type CachedResponse struct {
	body      []byte
	headers   http.Header
	status    int
	expiresAt time.Time
}

type CachingProxy struct {
	mu      sync.RWMutex
	cache   map[string]*CachedResponse
	ttl     time.Duration
	client  *http.Client
}

func NewCachingProxy(ttl time.Duration) *CachingProxy {
	return &CachingProxy{cache: make(map[string]*CachedResponse), ttl: ttl, client: &http.Client{Timeout: 10 * time.Second}}
}

func (p *CachingProxy) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet { http.Error(w, "only GET supported", http.StatusMethodNotAllowed); return }

	cacheKey := r.URL.String()

	p.mu.RLock()
	if cached, ok := p.cache[cacheKey]; ok && time.Now().Before(cached.expiresAt) {
		p.mu.RUnlock()
		fmt.Println("cache HIT:", cacheKey)
		for k, v := range cached.headers { w.Header()[k] = v }
		w.Header().Set("X-Cache", "HIT")
		w.WriteHeader(cached.status)
		w.Write(cached.body)
		return
	}
	p.mu.RUnlock()

	fmt.Println("cache MISS:", cacheKey)
	resp, err := p.client.Get(cacheKey)
	if err != nil { http.Error(w, err.Error(), http.StatusBadGateway); return }
	defer resp.Body.Close()
	body, _ := io.ReadAll(resp.Body)

	p.mu.Lock()
	p.cache[cacheKey] = &CachedResponse{body: body, headers: resp.Header.Clone(), status: resp.StatusCode, expiresAt: time.Now().Add(p.ttl)}
	p.mu.Unlock()

	w.Header().Set("X-Cache", "MISS")
	w.WriteHeader(resp.StatusCode)
	w.Write(body)
}

func main() {
	proxy := NewCachingProxy(30 * time.Second)
	fmt.Println("Caching proxy at :8080")
	http.ListenAndServe(":8080", proxy)
}
```

### Q280. Build a data validation framework.
```go
package main

import (
	"fmt"
	"regexp"
	"strings"
)

type Rule func(field string, value interface{}) error

func Required() Rule {
	return func(field string, value interface{}) error {
		if s, ok := value.(string); ok && strings.TrimSpace(s) == "" {
			return fmt.Errorf("%s is required", field)
		}
		return nil
	}
}

func MinLength(min int) Rule {
	return func(field string, value interface{}) error {
		if s, ok := value.(string); ok && len(s) < min {
			return fmt.Errorf("%s must be at least %d characters", field, min)
		}
		return nil
	}
}

func Email() Rule {
	re := regexp.MustCompile(`^[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,}$`)
	return func(field string, value interface{}) error {
		if s, ok := value.(string); ok && !re.MatchString(s) {
			return fmt.Errorf("%s must be a valid email", field)
		}
		return nil
	}
}

type Validator struct{ rules map[string][]Rule }

func NewValidator() *Validator { return &Validator{rules: make(map[string][]Rule)} }

func (v *Validator) Field(name string, rules ...Rule) *Validator { v.rules[name] = append(v.rules[name], rules...); return v }

func (v *Validator) Validate(data map[string]interface{}) []error {
	var errs []error
	for field, rules := range v.rules {
		val := data[field]
		for _, rule := range rules {
			if err := rule(field, val); err != nil { errs = append(errs, err) }
		}
	}
	return errs
}

func main() {
	v := NewValidator().
		Field("name", Required(), MinLength(2)).
		Field("email", Required(), Email()).
		Field("password", Required(), MinLength(8))

	data := map[string]interface{}{"name": "A", "email": "not-an-email", "password": ""}
	for _, err := range v.Validate(data) { fmt.Println("❌", err) }

	valid := map[string]interface{}{"name": "Alice", "email": "alice@example.com", "password": "secure123"}
	if errs := v.Validate(valid); len(errs) == 0 { fmt.Println("✓ valid") }
}
```

### Q281. Build an in-memory search engine.
```go
package main

import (
	"fmt"
	"math"
	"sort"
	"strings"
)

type Document struct{ ID int; Title, Body string }

type SearchEngine struct {
	docs  []Document
	index map[string]map[int]int // term -> docID -> frequency
}

func NewSearchEngine() *SearchEngine { return &SearchEngine{index: make(map[string]map[int]int)} }

func (se *SearchEngine) Add(doc Document) {
	se.docs = append(se.docs, doc)
	text := strings.ToLower(doc.Title + " " + doc.Body)
	for _, word := range strings.Fields(text) {
		word = strings.Trim(word, ".,!?")
		if se.index[word] == nil { se.index[word] = make(map[int]int) }
		se.index[word][doc.ID]++
	}
}

func (se *SearchEngine) Search(query string) []Document {
	terms := strings.Fields(strings.ToLower(query))
	scores := make(map[int]float64)
	N := float64(len(se.docs))

	for _, term := range terms {
		if postings, ok := se.index[term]; ok {
			idf := math.Log(N / float64(len(postings)))
			for docID, freq := range postings { scores[docID] += float64(freq) * idf }
		}
	}

	type scored struct{ doc Document; score float64 }
	var results []scored
	for docID, score := range scores {
		for _, doc := range se.docs {
			if doc.ID == docID { results = append(results, scored{doc, score}); break }
		}
	}
	sort.Slice(results, func(i, j int) bool { return results[i].score > results[j].score })

	docs := make([]Document, len(results))
	for i, r := range results { docs[i] = r.doc }
	return docs
}

func main() {
	se := NewSearchEngine()
	se.Add(Document{1, "Go Programming", "Go is an open source programming language"})
	se.Add(Document{2, "Python Basics", "Python is a popular programming language"})
	se.Add(Document{3, "Go Concurrency", "Go goroutines and channels for concurrency"})

	results := se.Search("go programming")
	for _, doc := range results { fmt.Printf("[%d] %s\n", doc.ID, doc.Title) }
}
```

### Q282. Build a simple ORM-like mapper.
```go
package main

import (
	"database/sql"
	"fmt"
	"reflect"
	"strings"

	_ "github.com/mattn/go-sqlite3"
)

func tableName(v interface{}) string {
	t := reflect.TypeOf(v)
	if t.Kind() == reflect.Ptr { t = t.Elem() }
	return strings.ToLower(t.Name()) + "s"
}

func insertQuery(v interface{}) (string, []interface{}) {
	t := reflect.TypeOf(v); val := reflect.ValueOf(v)
	if t.Kind() == reflect.Ptr { t = t.Elem(); val = val.Elem() }

	var cols []string
	var args []interface{}
	for i := 0; i < t.NumField(); i++ {
		f := t.Field(i)
		tag := f.Tag.Get("db")
		if tag == "" || tag == "-" || tag == "id" { continue }
		cols = append(cols, tag)
		args = append(args, val.Field(i).Interface())
	}
	placeholders := strings.Repeat("?,", len(cols))
	query := fmt.Sprintf("INSERT INTO %s (%s) VALUES (%s)", tableName(v), strings.Join(cols, ","), placeholders[:len(placeholders)-1])
	return query, args
}

type User struct {
	ID    int    `db:"id"`
	Name  string `db:"name"`
	Email string `db:"email"`
}

func main() {
	db, _ := sql.Open("sqlite3", ":memory:")
	db.Exec("CREATE TABLE users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, email TEXT)")

	u := User{Name: "Alice", Email: "alice@example.com"}
	q, args := insertQuery(u)
	fmt.Println("query:", q)
	result, _ := db.Exec(q, args...)
	id, _ := result.LastInsertId()
	fmt.Println("inserted id:", id)
}
```

### Q283–Q290: Pattern exercises (condensed)

```go
package main

import "fmt"

// Q283: Fibonacci generator using closure
func fibGen() func() int {
	a, b := 0, 1
	return func() int { a, b = b, a+b; return a }
}

// Q284: Flatten nested slice
func flatten(nested interface{}) []int {
	var result []int
	switch v := nested.(type) {
	case int: result = append(result, v)
	case []interface{}:
		for _, item := range v { result = append(result, flatten(item)...) }
	}
	return result
}

// Q285: Chunk slice into batches
func chunk[T any](s []T, size int) [][]T {
	var chunks [][]T
	for size < len(s) { s, chunks = s[size:], append(chunks, s[:size]) }
	return append(chunks, s)
}

// Q286: Zip two slices
func zip[T, U any](a []T, b []U) []struct{ First T; Second U } {
	n := len(a)
	if len(b) < n { n = len(b) }
	result := make([]struct{ First T; Second U }, n)
	for i := range result { result[i] = struct{ First T; Second U }{a[i], b[i]} }
	return result
}

// Q287: Group by
func groupBy[T any, K comparable](s []T, key func(T) K) map[K][]T {
	result := make(map[K][]T)
	for _, v := range s { k := key(v); result[k] = append(result[k], v) }
	return result
}

// Q288: Unique elements
func unique[T comparable](s []T) []T {
	seen := make(map[T]struct{})
	var result []T
	for _, v := range s {
		if _, ok := seen[v]; !ok { seen[v] = struct{}{}; result = append(result, v) }
	}
	return result
}

// Q289: Partition slice
func partition[T any](s []T, pred func(T) bool) ([]T, []T) {
	var yes, no []T
	for _, v := range s { if pred(v) { yes = append(yes, v) } else { no = append(no, v) } }
	return yes, no
}

// Q290: Sliding window
func windows[T any](s []T, size int) [][]T {
	var result [][]T
	for i := 0; i <= len(s)-size; i++ { result = append(result, s[i:i+size]) }
	return result
}

func main() {
	// Q283
	fib := fibGen()
	for i := 0; i < 8; i++ { fmt.Print(fib(), " ") }
	fmt.Println()

	// Q285
	fmt.Println(chunk([]int{1,2,3,4,5,6,7}, 3))

	// Q286
	fmt.Println(zip([]string{"a","b","c"}, []int{1,2,3}))

	// Q287
	words := []string{"go","python","java","gradle","gauge"}
	fmt.Println(groupBy(words, func(s string) byte { return s[0] }))

	// Q288
	fmt.Println(unique([]int{1,2,2,3,3,3,4}))

	// Q289
	evens, odds := partition([]int{1,2,3,4,5,6}, func(n int) bool { return n%2 == 0 })
	fmt.Println("evens:", evens, "odds:", odds)

	// Q290
	fmt.Println(windows([]int{1,2,3,4,5}, 3))
}
```

### Q291. Build a simple logger with levels.
```go
package main

import (
	"fmt"
	"io"
	"os"
	"time"
)

type Level int

const (
	DEBUG Level = iota
	INFO
	WARN
	ERROR
)

func (l Level) String() string { return [...]string{"DEBUG","INFO","WARN","ERROR"}[l] }

type Logger struct {
	level  Level
	output io.Writer
	prefix string
}

func NewLogger(level Level, prefix string) *Logger { return &Logger{level: level, output: os.Stdout, prefix: prefix} }

func (l *Logger) log(level Level, format string, args ...interface{}) {
	if level < l.level { return }
	ts := time.Now().Format("15:04:05")
	msg := fmt.Sprintf(format, args...)
	fmt.Fprintf(l.output, "[%s] [%s] %s %s\n", ts, level, l.prefix, msg)
}

func (l *Logger) Debug(f string, args ...interface{}) { l.log(DEBUG, f, args...) }
func (l *Logger) Info(f string, args ...interface{})  { l.log(INFO, f, args...) }
func (l *Logger) Warn(f string, args ...interface{})  { l.log(WARN, f, args...) }
func (l *Logger) Error(f string, args ...interface{}) { l.log(ERROR, f, args...) }

func main() {
	log := NewLogger(INFO, "[app]")
	log.Debug("this is hidden")
	log.Info("server started on port %d", 8080)
	log.Warn("high memory: %d%%", 85)
	log.Error("db connection failed: %s", "timeout")
}
```

### Q292. Build a simple event loop.
```go
package main

import (
	"fmt"
	"time"
)

type EventType string
type EventHandler func(data interface{})

type EventLoop struct {
	events   chan struct{ typ EventType; data interface{} }
	handlers map[EventType][]EventHandler
	quit     chan struct{}
}

func NewEventLoop() *EventLoop {
	return &EventLoop{
		events:   make(chan struct{ typ EventType; data interface{} }, 100),
		handlers: make(map[EventType][]EventHandler),
		quit:     make(chan struct{}),
	}
}

func (el *EventLoop) On(typ EventType, h EventHandler) { el.handlers[typ] = append(el.handlers[typ], h) }

func (el *EventLoop) Emit(typ EventType, data interface{}) {
	el.events <- struct{ typ EventType; data interface{} }{typ, data}
}

func (el *EventLoop) Run() {
	for {
		select {
		case <-el.quit: return
		case ev := <-el.events:
			for _, h := range el.handlers[ev.typ] { h(ev.data) }
		}
	}
}

func (el *EventLoop) Stop() { close(el.quit) }

func main() {
	loop := NewEventLoop()
	loop.On("message", func(data interface{}) { fmt.Println("received:", data) })
	loop.On("tick", func(data interface{}) { fmt.Println("tick:", data) })

	go loop.Run()

	loop.Emit("message", "hello")
	loop.Emit("tick", time.Now().Format("15:04:05"))
	loop.Emit("message", "world")

	time.Sleep(100 * time.Millisecond)
	loop.Stop()
}
```

### Q293. Implement consistent hashing.
```go
package main

import (
	"fmt"
	"hash/fnv"
	"sort"
)

type Ring struct {
	nodes    map[uint32]string
	sorted   []uint32
	replicas int
}

func NewRing(replicas int) *Ring { return &Ring{nodes: make(map[uint32]string), replicas: replicas} }

func (r *Ring) hash(key string) uint32 { h := fnv.New32a(); h.Write([]byte(key)); return h.Sum32() }

func (r *Ring) Add(node string) {
	for i := 0; i < r.replicas; i++ {
		h := r.hash(fmt.Sprintf("%s-%d", node, i))
		r.nodes[h] = node
		r.sorted = append(r.sorted, h)
	}
	sort.Slice(r.sorted, func(i, j int) bool { return r.sorted[i] < r.sorted[j] })
}

func (r *Ring) Get(key string) string {
	if len(r.sorted) == 0 { return "" }
	h := r.hash(key)
	idx := sort.Search(len(r.sorted), func(i int) bool { return r.sorted[i] >= h })
	if idx == len(r.sorted) { idx = 0 }
	return r.nodes[r.sorted[idx]]
}

func main() {
	ring := NewRing(3)
	ring.Add("server1"); ring.Add("server2"); ring.Add("server3")

	keys := []string{"user:1001", "user:1002", "product:abc", "session:xyz", "cache:1"}
	for _, k := range keys { fmt.Printf("%-20s → %s\n", k, ring.Get(k)) }
}
```

### Q294. Build a REPL (Read-Eval-Print Loop).
```go
package main

import (
	"bufio"
	"fmt"
	"math"
	"os"
	"strconv"
	"strings"
)

type REPL struct {
	vars    map[string]float64
	scanner *bufio.Scanner
}

func NewREPL() *REPL { return &REPL{vars: map[string]float64{"pi": math.Pi, "e": math.E}, scanner: bufio.NewScanner(os.Stdin)} }

func (r *REPL) eval(input string) string {
	input = strings.TrimSpace(input)
	if input == "" { return "" }

	// Assignment: x = 42
	if parts := strings.SplitN(input, "=", 2); len(parts) == 2 {
		name := strings.TrimSpace(parts[0])
		val, err := r.evalExpr(strings.TrimSpace(parts[1]))
		if err != nil { return "error: " + err.Error() }
		r.vars[name] = val
		return fmt.Sprintf("%s = %.6g", name, val)
	}

	val, err := r.evalExpr(input)
	if err != nil { return "error: " + err.Error() }
	return fmt.Sprintf("%.6g", val)
}

func (r *REPL) evalExpr(expr string) (float64, error) {
	expr = strings.TrimSpace(expr)
	if v, ok := r.vars[expr]; ok { return v, nil }
	if strings.HasPrefix(expr, "sqrt(") { inner := expr[5:len(expr)-1]; v, err := r.evalExpr(inner); return math.Sqrt(v), err }
	return strconv.ParseFloat(expr, 64)
}

func (r *REPL) Run() {
	fmt.Println("Go REPL (type 'exit' to quit)")
	for {
		fmt.Print(">> ")
		if !r.scanner.Scan() { break }
		line := r.scanner.Text()
		if line == "exit" { fmt.Println("bye!"); break }
		if result := r.eval(line); result != "" { fmt.Println(result) }
	}
}

func main() { NewREPL().Run() }
```

### Q295. Build a file watcher with event callbacks.
```go
package main

import (
	"context"
	"fmt"
	"os"
	"sync"
	"time"
)

type FileEvent struct{ Path string; Modified time.Time }
type FileHandler func(FileEvent)

type FileWatcher struct {
	mu       sync.Mutex
	watched  map[string]time.Time
	handlers []FileHandler
	interval time.Duration
}

func NewFileWatcher(interval time.Duration) *FileWatcher {
	return &FileWatcher{watched: make(map[string]time.Time), interval: interval}
}

func (fw *FileWatcher) Watch(path string) {
	fw.mu.Lock(); defer fw.mu.Unlock()
	info, err := os.Stat(path)
	if err != nil { return }
	fw.watched[path] = info.ModTime()
}

func (fw *FileWatcher) OnChange(h FileHandler) { fw.mu.Lock(); defer fw.mu.Unlock(); fw.handlers = append(fw.handlers, h) }

func (fw *FileWatcher) Start(ctx context.Context) {
	ticker := time.NewTicker(fw.interval)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done(): return
		case <-ticker.C: fw.check()
		}
	}
}

func (fw *FileWatcher) check() {
	fw.mu.Lock(); defer fw.mu.Unlock()
	for path, lastMod := range fw.watched {
		info, err := os.Stat(path)
		if err != nil { continue }
		if info.ModTime().After(lastMod) {
			fw.watched[path] = info.ModTime()
			event := FileEvent{path, info.ModTime()}
			for _, h := range fw.handlers { go h(event) }
		}
	}
}

func main() {
	os.WriteFile("/tmp/watch_test.txt", []byte("initial"), 0644)
	defer os.Remove("/tmp/watch_test.txt")

	watcher := NewFileWatcher(100 * time.Millisecond)
	watcher.Watch("/tmp/watch_test.txt")
	watcher.OnChange(func(e FileEvent) { fmt.Printf("changed: %s at %v\n", e.Path, e.Modified.Format("15:04:05.000")) })

	ctx, cancel := context.WithTimeout(context.Background(), 1*time.Second)
	defer cancel()

	go watcher.Start(ctx)

	time.Sleep(200 * time.Millisecond)
	os.WriteFile("/tmp/watch_test.txt", []byte("modified!"), 0644)
	<-ctx.Done()
}
```

### Q296. Build a simple circuit breaker with metrics.
```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

type Metrics struct{ success, failure, rejected int64 }

type AdvancedCB struct {
	mu          sync.Mutex
	state       string // closed, open, half-open
	failures    int
	successes   int
	threshold   int
	resetAfter  time.Duration
	openedAt    time.Time
	metrics     Metrics
}

func NewAdvancedCB(threshold int, resetAfter time.Duration) *AdvancedCB {
	return &AdvancedCB{state: "closed", threshold: threshold, resetAfter: resetAfter}
}

func (cb *AdvancedCB) Call(f func() error) error {
	cb.mu.Lock()
	switch cb.state {
	case "open":
		if time.Since(cb.openedAt) > cb.resetAfter { cb.state = "half-open"; cb.successes = 0
		} else { cb.metrics.rejected++; cb.mu.Unlock(); return errors.New("circuit open") }
	}
	cb.mu.Unlock()

	err := f()

	cb.mu.Lock(); defer cb.mu.Unlock()
	if err != nil {
		cb.failures++; cb.metrics.failure++
		if cb.state == "half-open" || cb.failures >= cb.threshold {
			cb.state = "open"; cb.openedAt = time.Now()
			fmt.Printf("  ⚡ circuit opened after %d failures\n", cb.failures)
		}
	} else {
		cb.metrics.success++
		if cb.state == "half-open" {
			cb.successes++
			if cb.successes >= 2 { cb.state = "closed"; cb.failures = 0; fmt.Println("  ✓ circuit closed") }
		} else { cb.failures = 0 }
	}
	return err
}

func (cb *AdvancedCB) Stats() Metrics { cb.mu.Lock(); defer cb.mu.Unlock(); return cb.metrics }

func main() {
	cb := NewAdvancedCB(3, 200*time.Millisecond)
	fail := errors.New("service down")

	for i := 0; i < 10; i++ {
		var err error
		if i < 4 { err = cb.Call(func() error { return fail })
		} else if i < 7 { err = cb.Call(func() error { return nil })
		} else { err = cb.Call(func() error { return fail }) }
		fmt.Printf("call %d: state=%s err=%v\n", i+1, cb.state, err)
		time.Sleep(50 * time.Millisecond)
	}
	fmt.Printf("metrics: %+v\n", cb.Stats())
}
```

### Q297. Build a token bucket rate limiter.
```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type TokenBucket struct {
	mu         sync.Mutex
	tokens     float64
	maxTokens  float64
	refillRate float64 // tokens per second
	lastRefill time.Time
}

func NewTokenBucket(maxTokens, refillRate float64) *TokenBucket {
	return &TokenBucket{tokens: maxTokens, maxTokens: maxTokens, refillRate: refillRate, lastRefill: time.Now()}
}

func (tb *TokenBucket) Allow() bool {
	tb.mu.Lock(); defer tb.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(tb.lastRefill).Seconds()
	tb.tokens = min64(tb.maxTokens, tb.tokens+elapsed*tb.refillRate)
	tb.lastRefill = now

	if tb.tokens >= 1 { tb.tokens--; return true }
	return false
}

func min64(a, b float64) float64 { if a < b { return a }; return b }

func main() {
	// 5 tokens, refill at 2 per second
	tb := NewTokenBucket(5, 2)

	allowed, blocked := 0, 0
	start := time.Now()

	for i := 0; i < 20; i++ {
		if tb.Allow() { allowed++; fmt.Printf("[%3dms] ✓ request %d allowed\n", time.Since(start).Milliseconds(), i+1)
		} else { blocked++; fmt.Printf("[%3dms] ✗ request %d blocked\n", time.Since(start).Milliseconds(), i+1) }
		time.Sleep(80 * time.Millisecond)
	}
	fmt.Printf("\nallowed: %d blocked: %d\n", allowed, blocked)
}
```

### Q298. Build a simple HTTP load tester.
```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"sync"
	"sync/atomic"
	"time"
)

type LoadTestResult struct {
	TotalRequests  int64
	SuccessCount   int64
	FailureCount   int64
	TotalDuration  time.Duration
	AvgLatency     time.Duration
	P99Latency     time.Duration
	RequestsPerSec float64
}

func loadTest(ctx context.Context, url string, concurrency int, duration time.Duration) LoadTestResult {
	var (
		total, success, failure int64
		latencies               []int64
		mu                      sync.Mutex
	)

	client := &http.Client{Timeout: 5 * time.Second}
	start := time.Now()
	deadline := time.Now().Add(duration)

	var wg sync.WaitGroup
	for i := 0; i < concurrency; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for time.Now().Before(deadline) {
				reqStart := time.Now()
				resp, err := client.Get(url)
				latency := time.Since(reqStart).Nanoseconds()

				atomic.AddInt64(&total, 1)
				if err != nil || resp.StatusCode >= 500 {
					atomic.AddInt64(&failure, 1)
				} else {
					atomic.AddInt64(&success, 1)
					resp.Body.Close()
				}
				mu.Lock(); latencies = append(latencies, latency); mu.Unlock()
			}
		}()
	}
	wg.Wait()

	elapsed := time.Since(start)
	avgLatency := time.Duration(0)
	if len(latencies) > 0 {
		var sum int64
		for _, l := range latencies { sum += l }
		avgLatency = time.Duration(sum / int64(len(latencies)))
	}

	return LoadTestResult{
		TotalRequests:  total,
		SuccessCount:   success,
		FailureCount:   failure,
		TotalDuration:  elapsed,
		AvgLatency:     avgLatency,
		RequestsPerSec: float64(total) / elapsed.Seconds(),
	}
}

func main() {
	ctx := context.Background()
	result := loadTest(ctx, "https://httpbin.org/get", 5, 2*time.Second)

	fmt.Printf("Total: %d\n", result.TotalRequests)
	fmt.Printf("Success: %d | Failure: %d\n", result.SuccessCount, result.FailureCount)
	fmt.Printf("RPS: %.1f\n", result.RequestsPerSec)
	fmt.Printf("Avg Latency: %v\n", result.AvgLatency)
}
```

### Q299. Build a simple service registry.
```go
package main

import (
	"fmt"
	"math/rand"
	"sync"
	"time"
)

type ServiceInstance struct {
	ID       string
	Address  string
	Port     int
	Healthy  bool
	LastSeen time.Time
}

type Registry struct {
	mu       sync.RWMutex
	services map[string][]*ServiceInstance
}

func NewRegistry() *Registry { return &Registry{services: make(map[string][]*ServiceInstance)} }

func (r *Registry) Register(name string, inst *ServiceInstance) {
	r.mu.Lock(); defer r.mu.Unlock()
	inst.LastSeen = time.Now(); inst.Healthy = true
	for _, s := range r.services[name] {
		if s.ID == inst.ID { *s = *inst; return }
	}
	r.services[name] = append(r.services[name], inst)
	fmt.Printf("registered: %s at %s:%d\n", name, inst.Address, inst.Port)
}

func (r *Registry) Heartbeat(name, id string) {
	r.mu.Lock(); defer r.mu.Unlock()
	for _, s := range r.services[name] { if s.ID == id { s.LastSeen = time.Now(); return } }
}

func (r *Registry) Discover(name string) *ServiceInstance {
	r.mu.RLock(); defer r.mu.RUnlock()
	var healthy []*ServiceInstance
	for _, s := range r.services[name] {
		if s.Healthy && time.Since(s.LastSeen) < 5*time.Second { healthy = append(healthy, s) }
	}
	if len(healthy) == 0 { return nil }
	return healthy[rand.Intn(len(healthy))]
}

func (r *Registry) Deregister(name, id string) {
	r.mu.Lock(); defer r.mu.Unlock()
	svc := r.services[name]
	for i, s := range svc {
		if s.ID == id { r.services[name] = append(svc[:i], svc[i+1:]...); fmt.Printf("deregistered: %s/%s\n", name, id); return }
	}
}

func main() {
	reg := NewRegistry()
	reg.Register("api", &ServiceInstance{ID: "api-1", Address: "10.0.0.1", Port: 8080})
	reg.Register("api", &ServiceInstance{ID: "api-2", Address: "10.0.0.2", Port: 8080})
	reg.Register("db",  &ServiceInstance{ID: "db-1",  Address: "10.0.0.10", Port: 5432})

	for i := 0; i < 5; i++ {
		inst := reg.Discover("api")
		if inst != nil { fmt.Printf("  routing to %s:%d\n", inst.Address, inst.Port) }
	}

	reg.Deregister("api", "api-1")
	inst := reg.Discover("api")
	fmt.Printf("after deregister: %s:%d\n", inst.Address, inst.Port)
}
```

### Q300. Build a complete mini web framework.
```go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"time"
)

// Context wraps http.Request/ResponseWriter
type Context struct {
	W      http.ResponseWriter
	R      *http.Request
	params map[string]string
}

func (c *Context) JSON(status int, v interface{}) {
	c.W.Header().Set("Content-Type", "application/json")
	c.W.WriteHeader(status)
	json.NewEncoder(c.W).Encode(v)
}

func (c *Context) BindJSON(v interface{}) error { return json.NewDecoder(c.R.Body).Decode(v) }
func (c *Context) Param(key string) string      { return c.params[key] }
func (c *Context) Query(key string) string      { return c.R.URL.Query().Get(key) }

// Handler type
type HandlerFunc func(*Context)
type Middleware func(HandlerFunc) HandlerFunc

// Framework
type Framework struct {
	mux         *http.ServeMux
	middlewares []Middleware
}

func New() *Framework { return &Framework{mux: http.NewServeMux()} }

func (f *Framework) Use(m Middleware) { f.middlewares = append(f.middlewares, m) }

func (f *Framework) handle(method, path string, handler HandlerFunc) {
	final := handler
	for i := len(f.middlewares) - 1; i >= 0; i-- { final = f.middlewares[i](final) }

	f.mux.HandleFunc(method+" "+path, func(w http.ResponseWriter, r *http.Request) {
		ctx := &Context{W: w, R: r, params: make(map[string]string)}
		final(ctx)
	})
}

func (f *Framework) GET(path string, h HandlerFunc)    { f.handle("GET", path, h) }
func (f *Framework) POST(path string, h HandlerFunc)   { f.handle("POST", path, h) }
func (f *Framework) DELETE(path string, h HandlerFunc) { f.handle("DELETE", path, h) }

func (f *Framework) Run(addr string) error {
	fmt.Printf("🚀 server running at %s\n", addr)
	return http.ListenAndServe(addr, f.mux)
}

// Built-in middleware
func Logger() Middleware {
	return func(next HandlerFunc) HandlerFunc {
		return func(c *Context) {
			start := time.Now()
			next(c)
			log.Printf("%s %s %v", c.R.Method, c.R.URL.Path, time.Since(start))
		}
	}
}

func Recovery() Middleware {
	return func(next HandlerFunc) HandlerFunc {
		return func(c *Context) {
			defer func() {
				if r := recover(); r != nil {
					c.JSON(500, map[string]interface{}{"error": fmt.Sprintf("%v", r)})
				}
			}()
			next(c)
		}
	}
}

func main() {
	app := New()
	app.Use(Logger())
	app.Use(Recovery())

	// Routes
	app.GET("/", func(c *Context) { c.JSON(200, map[string]string{"message": "Welcome to Go Framework!"}) })

	app.GET("/api/users", func(c *Context) {
		page := c.Query("page")
		c.JSON(200, map[string]interface{}{
			"page": page,
			"users": []map[string]interface{}{
				{"id": 1, "name": "Alice"},
				{"id": 2, "name": "Bob"},
			},
		})
	})

	app.POST("/api/users", func(c *Context) {
		var body map[string]interface{}
		if err := c.BindJSON(&body); err != nil { c.JSON(400, map[string]string{"error": "invalid JSON"}); return }
		body["id"] = 3
		c.JSON(201, body)
	})

	app.GET("/panic", func(c *Context) { panic("intentional panic — recovery middleware catches this!") })

	app.Run(":8080")
}

// Test with:
// curl http://localhost:8080/
// curl http://localhost:8080/api/users?page=1
// curl -X POST http://localhost:8080/api/users -d '{"name":"Charlie"}'
// curl http://localhost:8080/panic
```

---

## Summary — All 300 Problems

| # | Topic | Questions |
|---|-------|-----------|
| 1 | Variables, Constants & Types | Q1–Q8 |
| 2 | Control Flow | Q9–Q15 |
| 3 | Functions | Q16–Q23 |
| 4 | Arrays, Slices & Maps | Q24–Q32 |
| 5 | Structs & Methods | Q33–Q40 |
| 6 | Interfaces | Q41–Q48 |
| 7 | Pointers | Q49–Q52 |
| 8 | Error Handling | Q53–Q57 |
| 9 | Goroutines & Concurrency | Q58–Q67 |
| 10 | Strings & Runes | Q68–Q72 |
| 11 | File I/O & OS | Q73–Q76 |
| 12 | Generics | Q77–Q80 |
| 13 | Packages & Modules | Q81–Q84 |
| 14 | Testing | Q85–Q89 |
| 15 | Advanced Patterns | Q90–Q100 |
| 16 | `time` Package | Q101–Q108 |
| 17 | `io` and `bufio` | Q109–Q114 |
| 18 | `net/http` Deep Dive | Q115–Q123 |
| 19 | `encoding` Packages | Q124–Q129 |
| 20 | `sync` Deep Dive | Q130–Q135 |
| 21 | `os`, `filepath`, `flag` | Q136–Q141 |
| 22 | `database/sql` | Q142–Q147 |
| 23 | `crypto` & Security | Q148–Q152 |
| 24 | Logging | Q153–Q157 |
| 25 | `math`, `rand`, `sort` | Q158–Q165 |
| 26–27 | Advanced Concurrency | Q166–Q180 |
| 28 | CLI Tools | Q181–Q188 |
| 29 | Project Structure & Architecture | Q189–Q196 |
| 30 | Performance & Profiling | Q197–Q204 |
| 31 | Real-World Patterns | Q205–Q215 |
| 32 | `text/template` & `html/template` | Q216–Q220 |
| 33 | `net` & Networking | Q221–Q227 |
| 34 | Testing Advanced | Q228–Q235 |
| 35 | Reflection & Code Generation | Q236–Q241 |
| 36 | `bufio`, `bytes`, `strings` | Q242–Q247 |
| 37 | `os/signal` & System Interop | Q248–Q252 |
| 38 | Go Modules Advanced | Q253–Q257 |
| 39 | Miscellaneous Useful Patterns | Q258–Q270 |
| 40 | Final Projects & Capstone | Q271–Q300 |

**Total: 300 problems covering the complete Go ecosystem.**
