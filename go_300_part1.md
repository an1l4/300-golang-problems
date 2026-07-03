# 100 Go Language Problems — Topic by Topic

---

## TOPIC 1: Variables, Constants & Basic Types (Q1–Q8)

---

### Q1. Declare variables using `var`, short declaration, and multiple assignment.

```go
package main

import "fmt"

func main() {
    var a int = 10
    var b = 20          // type inferred
    c := 30             // short declaration

    var x, y, z int = 1, 2, 3

    fmt.Println(a, b, c)
    fmt.Println(x, y, z)
}
```
**Output:** `10 20 30` / `1 2 3`

---

### Q2. Demonstrate all basic data types in Go.

```go
package main

import "fmt"

func main() {
    var i int = 42
    var f float64 = 3.14
    var b bool = true
    var s string = "hello"
    var r rune = 'A'      // alias for int32
    var by byte = 255     // alias for uint8

    fmt.Printf("int=%d float64=%.2f bool=%v string=%s rune=%c byte=%d\n",
        i, f, b, s, r, by)
}
```
**Output:** `int=42 float64=3.14 bool=true string=hello rune=A byte=255`

---

### Q3. Use constants and `iota` to create an enum-like set.

```go
package main

import "fmt"

type Weekday int

const (
    Sunday Weekday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)

func main() {
    fmt.Println(Sunday, Monday, Tuesday, Saturday) // 0 1 2 6
}
```

---

### Q4. Demonstrate type conversion between numeric types.

```go
package main

import "fmt"

func main() {
    var i int = 42
    f := float64(i)
    u := uint(f)
    fmt.Println(i, f, u) // 42 42 42

    // string <-> []byte
    s := "hello"
    b := []byte(s)
    s2 := string(b)
    fmt.Println(s, b, s2)
}
```

---

### Q5. Show zero values for different types.

```go
package main

import "fmt"

func main() {
    var i int
    var f float64
    var b bool
    var s string
    var p *int

    fmt.Printf("int=%d, float64=%f, bool=%v, string=%q, pointer=%v\n",
        i, f, b, s, p)
}
```
**Output:** `int=0, float64=0.000000, bool=false, string="", pointer=<nil>`

---

### Q6. Use `fmt.Sprintf` for string formatting.

```go
package main

import "fmt"

func main() {
    name := "Gopher"
    age := 10
    score := 98.5

    result := fmt.Sprintf("Name: %s, Age: %d, Score: %.1f%%", name, age, score) // Sprintf store the formatted sting
    fmt.Println(result) // Printf actullay print the value
}
```
**Output:** `Name: Gopher, Age: 10, Score: 98.5%`

---

### Q7. Demonstrate typed vs untyped constants.

```go
package main

import "fmt"

const untypedPI = 3.14159   // untyped — flexible
const typedPI float32 = 3.14159

func main() {
    var x float64 = untypedPI  // OK — untyped adapts
    // var y float64 = typedPI // ERROR — type mismatch
    fmt.Println(x)
}
```

---

### Q8. Use `_` (blank identifier) to discard values.

```go
package main

import "fmt"

func minMax(a, b int) (int, int) {
    if a < b {
        return a, b
    }
    return b, a
}

func main() {
    _, max := minMax(3, 7)
    fmt.Println("Max:", max)
}
```

---

## TOPIC 2: Control Flow (Q9–Q15)

---

### Q9. Use `if`, `else if`, `else` with an init statement.

```go
package main

import "fmt"

func classify(n int) string {
    if n < 0 {
        return "negative"
    } else if n == 0 {
        return "zero"
    } else {
        return "positive"
    }
}

func main() {
    // if with init statement
    if x := 10; x > 5 {
        fmt.Println("x is greater than 5")
    }
    fmt.Println(classify(-3), classify(0), classify(5))
}
```

---

### Q10. Demonstrate all forms of `for` loop.

```go
package main

import "fmt"

func main() {
    // C-style
    for i := 0; i < 3; i++ {
        fmt.Print(i, " ")
    }
    fmt.Println()

    // while-style
    n := 1
    for n < 8 {
        n *= 2
    }
    fmt.Println(n)

    // infinite with break
    count := 0
    for {
        count++
        if count == 3 {
            break
        }
    }
    fmt.Println(count)

    // range over slice
    nums := []int{10, 20, 30}
    for i, v := range nums {
        fmt.Printf("index=%d value=%d\n", i, v)
    }
}
```

---

### Q11. Use `switch` with multiple cases and fallthrough.

```go
package main

import "fmt"

func dayType(day string) string {
    switch day {
    case "Saturday", "Sunday":
        return "Weekend"
    case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday":
        return "Weekday"
    default:
        return "Unknown"
    }
}

func main() {
    fmt.Println(dayType("Monday"))
    fmt.Println(dayType("Sunday"))

    // fallthrough
    x := 1
    switch x {
    case 1:
        fmt.Println("one")
        fallthrough
    case 2:
        fmt.Println("two (via fallthrough)")
    case 3:
        fmt.Println("three")
    }
}
```

---

### Q12. Use `goto` and labeled `break`/`continue`.

```go
package main

import "fmt"

func main() {
    // Labeled break — exits outer loop
outer:
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            if i == 1 && j == 1 {
                break outer
            }
            fmt.Printf("(%d,%d) ", i, j)
        }
    }
    fmt.Println()

    // goto
    i := 0
loop:
    if i < 3 {
        fmt.Println(i)
        i++
        goto loop
    }
}
```

---

### Q13. Use type switch to handle different types.

```go
package main

import "fmt"

func typeCheck(i interface{}) string {
    switch v := i.(type) {
    case int:
        return fmt.Sprintf("int: %d", v)
    case string:
        return fmt.Sprintf("string: %s", v)
    case bool:
        return fmt.Sprintf("bool: %v", v)
    default:
        return fmt.Sprintf("unknown type: %T", v)
    }
}

func main() {
    fmt.Println(typeCheck(42))
    fmt.Println(typeCheck("hello"))
    fmt.Println(typeCheck(true))
    fmt.Println(typeCheck(3.14))
}
```

---

### Q14. Use `defer` to ensure cleanup runs.

```go
package main

import "fmt"

func process() {
    defer fmt.Println("cleanup done") // runs last
    fmt.Println("processing...")
    fmt.Println("still processing...")
}

func main() {
    process()

    // Multiple defers execute in LIFO order
    for i := 0; i < 3; i++ {
        defer fmt.Println("deferred:", i)
    }
    fmt.Println("main end")
}
```
**Output order:** `processing... → still processing... → cleanup done`, then `main end → deferred:2 → deferred:1 → deferred:0`

---

### Q15. Demonstrate `panic` and `recover`.

```go
package main

import "fmt"

func safeDiv(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    result = a / b
    return
}

func main() {
    r, err := safeDiv(10, 2)
    fmt.Println(r, err) // 5 <nil>

    r, err = safeDiv(10, 0)
    fmt.Println(r, err) // 0 recovered: runtime error: integer divide by zero
}
```

---

## TOPIC 3: Functions (Q16–Q23)

---

### Q16. Multiple return values and named returns.

```go
package main

import (
    "errors"
    "fmt"
)

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Named return values
func stats(nums []int) (min, max, sum int) {
    min, max = nums[0], nums[0]
    for _, n := range nums {
        if n < min { min = n }
        if n > max { max = n }
        sum += n
    }
    return // naked return
}

func main() {
    r, err := divide(10, 3)
    fmt.Printf("%.4f %v\n", r, err)

    mn, mx, s := stats([]int{3, 1, 4, 1, 5, 9})
    fmt.Println(mn, mx, s)
}
```

---

### Q17. Variadic functions.

```go
package main

import "fmt"

func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

func main() {
    fmt.Println(sum(1, 2, 3))          // 6
    fmt.Println(sum(1, 2, 3, 4, 5))   // 15

    nums := []int{10, 20, 30}
    fmt.Println(sum(nums...))          // 60 — spread slice
}
```

---

### Q18. First-class functions — assign, pass, and return functions.

```go
package main

import "fmt"

func apply(f func(int) int, val int) int {
    return f(val)
}

func multiplier(factor int) func(int) int {
    return func(x int) int {
        return x * factor
    }
}

func main() {
    double := func(x int) int { return x * 2 }
    fmt.Println(apply(double, 5))   // 10

    triple := multiplier(3)
    fmt.Println(triple(7))          // 21
}
```

---

### Q19. Closures — capture and modify outer variables.

```go
package main

import "fmt"

func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

func main() {
    c1 := counter()
    c2 := counter()

    fmt.Println(c1(), c1(), c1()) // 1 2 3
    fmt.Println(c2(), c2())       // 1 2 — independent state
}
```

---

### Q20. Recursive functions with memoization.

```go
package main

import "fmt"

var memo = map[int]int{}

func fib(n int) int {
    if n <= 1 {
        return n
    }
    if v, ok := memo[n]; ok {
        return v
    }
    result := fib(n-1) + fib(n-2)
    memo[n] = result
    return result
}

func main() {
    for i := 0; i <= 10; i++ {
        fmt.Printf("fib(%d)=%d\n", i, fib(i))
    }
}
```

---

### Q21. Function types and method expressions.

```go
package main

import "fmt"

type MathFunc func(int, int) int

func operate(a, b int, op MathFunc) int {
    return op(a, b)
}

func add(a, b int) int { return a + b }
func mul(a, b int) int { return a * b }

func main() {
    ops := []MathFunc{add, mul}
    for _, op := range ops {
        fmt.Println(operate(3, 4, op))
    }
}
```

---

### Q22. `init` functions and their execution order.

```go
package main

import "fmt"

var config string

func init() {
    config = "initialized"
    fmt.Println("init() ran")
}

func main() {
    fmt.Println("main() ran, config =", config)
}
```
**Note:** Multiple `init()` functions are allowed per file; they run in declaration order before `main()`.

---

### Q23. Higher-order functions: map, filter, reduce pattern.

```go
package main

import "fmt"

func mapSlice(s []int, f func(int) int) []int {
    result := make([]int, len(s))
    for i, v := range s {
        result[i] = f(v)
    }
    return result
}

func filter(s []int, f func(int) bool) []int {
    var result []int
    for _, v := range s {
        if f(v) {
            result = append(result, v)
        }
    }
    return result
}

func reduce(s []int, init int, f func(int, int) int) int {
    acc := init
    for _, v := range s {
        acc = f(acc, v)
    }
    return acc
}

func main() {
    nums := []int{1, 2, 3, 4, 5}
    doubled := mapSlice(nums, func(n int) int { return n * 2 })
    evens := filter(nums, func(n int) bool { return n%2 == 0 })
    total := reduce(nums, 0, func(a, b int) int { return a + b })

    fmt.Println(doubled) // [2 4 6 8 10]
    fmt.Println(evens)   // [2 4]
    fmt.Println(total)   // 15
}
```

---

## TOPIC 4: Arrays, Slices & Maps (Q24–Q32)

---

### Q24. Arrays — declaration, initialization, iteration.

```go
package main

import "fmt"

func main() {
    var a [3]int                      // zero-valued
    b := [3]int{10, 20, 30}          // literal
    c := [...]int{1, 2, 3, 4, 5}    // size inferred

    a[0] = 100
    fmt.Println(a, b, c)
    fmt.Println("len(c):", len(c))

    // arrays are value types — copy
    d := b
    d[0] = 999
    fmt.Println("b unchanged:", b)
}
```

---

### Q25. Slice operations — append, copy, slicing.

```go
package main

import "fmt"

func main() {
    s := []int{1, 2, 3}
    s = append(s, 4, 5)
    fmt.Println(s) // [1 2 3 4 5]

    // Slicing [low:high:max]
    sub := s[1:4]
    fmt.Println(sub) // [2 3 4]

    // copy
    dst := make([]int, len(s))
    n := copy(dst, s)
    fmt.Println(dst, n)

    // 2D slice
    matrix := [][]int{
        {1, 2, 3},
        {4, 5, 6},
    }
    fmt.Println(matrix[1][2]) // 6
}
```

---

### Q26. Demonstrate slice internals: length vs capacity.

```go
package main

import "fmt"

func main() {
    s := make([]int, 3, 6)
    fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)

    s = append(s, 10)
    fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)

    // Slices share underlying array
    a := []int{1, 2, 3, 4, 5}
    b := a[1:3]
    b[0] = 99
    fmt.Println(a) // [1 99 3 4 5] — a is affected!
}
```

---

### Q27. Maps — CRUD operations and existence check.

```go
package main

import "fmt"

func main() {
    // Create
    m := map[string]int{
        "alice": 90,
        "bob":   85,
    }

    // Read with existence check
    score, ok := m["alice"]
    fmt.Println(score, ok) // 90 true

    _, ok = m["charlie"]
    fmt.Println(ok) // false

    // Update
    m["bob"] = 95

    // Delete
    delete(m, "alice")

    // Iterate (order not guaranteed)
    for k, v := range m {
        fmt.Printf("%s: %d\n", k, v)
    }
}
```

---

### Q28. Word frequency counter using a map.

```go
package main

import (
    "fmt"
    "strings"
)

func wordFreq(text string) map[string]int {
    freq := make(map[string]int)
    for _, word := range strings.Fields(text) {
        freq[strings.ToLower(word)]++
    }
    return freq
}

func main() {
    text := "the quick brown fox jumps over the lazy dog the fox"
    freq := wordFreq(text)
    for k, v := range freq {
        fmt.Printf("%-10s: %d\n", k, v)
    }
}
```

---

### Q29. Implement a Set using `map[T]struct{}`.

```go
package main

import "fmt"

type Set[T comparable] struct {
    items map[T]struct{}
}

func NewSet[T comparable]() *Set[T] {
    return &Set[T]{items: make(map[T]struct{})}
}

func (s *Set[T]) Add(v T)      { s.items[v] = struct{}{} }
func (s *Set[T]) Remove(v T)   { delete(s.items, v) }
func (s *Set[T]) Contains(v T) bool { _, ok := s.items[v]; return ok }

func main() {
    s := NewSet[string]()
    s.Add("go")
    s.Add("python")
    s.Add("go")
    fmt.Println(s.Contains("go"))     // true
    fmt.Println(s.Contains("java"))   // false
    fmt.Println(len(s.items))         // 2
}
```

---

### Q30. Slice tricks — remove element, insert, reverse.

```go
package main

import "fmt"

func removeAt(s []int, i int) []int {
    return append(s[:i], s[i+1:]...)
}

func insertAt(s []int, i, v int) []int {
    s = append(s, 0)
    copy(s[i+1:], s[i:])
    s[i] = v
    return s
}

func reverse(s []int) {
    for l, r := 0, len(s)-1; l < r; l, r = l+1, r-1 {
        s[l], s[r] = s[r], s[l]
    }
}

func main() {
    s := []int{1, 2, 3, 4, 5}
    s = removeAt(s, 2)
    fmt.Println(s) // [1 2 4 5]

    s = insertAt(s, 1, 99)
    fmt.Println(s) // [1 99 2 4 5]

    reverse(s)
    fmt.Println(s) // [5 4 2 99 1]
}
```

---

### Q31. Nested maps (map of maps).

```go
package main

import "fmt"

func main() {
    db := map[string]map[string]int{
        "alice": {"math": 90, "science": 85},
        "bob":   {"math": 75, "science": 92},
    }

    for student, scores := range db {
        fmt.Printf("%s: ", student)
        for subject, score := range scores {
            fmt.Printf("%s=%d ", subject, score)
        }
        fmt.Println()
    }
}
```

---

### Q32. Sort a slice using `sort` package.

```go
package main

import (
    "fmt"
    "sort"
)

type Person struct {
    Name string
    Age  int
}

func main() {
    // Sort ints
    nums := []int{5, 3, 1, 4, 2}
    sort.Ints(nums)
    fmt.Println(nums)

    // Sort strings
    words := []string{"banana", "apple", "cherry"}
    sort.Strings(words)
    fmt.Println(words)

    // Sort custom struct
    people := []Person{{"Bob", 30}, {"Alice", 25}, {"Charlie", 35}}
    sort.Slice(people, func(i, j int) bool {
        return people[i].Age < people[j].Age
    })
    fmt.Println(people)
}
```

---

## TOPIC 5: Structs & Methods (Q33–Q40)

---

### Q33. Define a struct with methods (value & pointer receivers).

```go
package main

import "fmt"

type Rectangle struct {
    Width, Height float64
}

// Value receiver — doesn't modify
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Pointer receiver — modifies struct
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

func (r Rectangle) String() string {
    return fmt.Sprintf("Rectangle(%.1f x %.1f)", r.Width, r.Height)
}

func main() {
    rect := Rectangle{Width: 4, Height: 3}
    fmt.Println(rect.Area())  // 12
    rect.Scale(2)
    fmt.Println(rect)         // Rectangle(8.0 x 6.0)
}
```

---

### Q34. Struct embedding (composition).

```go
package main

import "fmt"

type Animal struct {
    Name string
}

func (a Animal) Speak() string {
    return a.Name + " makes a sound"
}

type Dog struct {
    Animal        // embedded
    Breed string
}

func (d Dog) Speak() string { // override
    return d.Name + " barks!"
}

func main() {
    d := Dog{
        Animal: Animal{Name: "Rex"},
        Breed:  "Labrador",
    }
    fmt.Println(d.Speak())        // Rex barks!
    fmt.Println(d.Animal.Speak()) // Rex makes a sound
    fmt.Println(d.Name)           // promoted field
}
```

---

### Q35. Struct tags and JSON encoding/decoding.

```go
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    ID       int    `json:"id"`
    Username string `json:"username"`
    Password string `json:"-"`         // never serialized
    Age      int    `json:"age,omitempty"` // omit if zero
}

func main() {
    u := User{ID: 1, Username: "gopher", Password: "secret", Age: 0}

    data, _ := json.Marshal(u)
    fmt.Println(string(data))
    // {"id":1,"username":"gopher"}

    jsonStr := `{"id":2,"username":"alice","age":25}`
    var u2 User
    json.Unmarshal([]byte(jsonStr), &u2)
    fmt.Println(u2)
}
```

---

### Q36. Constructor pattern and functional options.

```go
package main

import "fmt"

type Server struct {
    host    string
    port    int
    timeout int
}

type Option func(*Server)

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}

func WithTimeout(t int) Option {
    return func(s *Server) { s.timeout = t }
}

func NewServer(host string, opts ...Option) *Server {
    s := &Server{host: host, port: 8080, timeout: 30}
    for _, opt := range opts {
        opt(s)
    }
    return s
}

func main() {
    s := NewServer("localhost", WithPort(9090), WithTimeout(60))
    fmt.Printf("%+v\n", *s)
}
```

---

### Q37. Anonymous structs and struct comparison.

```go
package main

import "fmt"

func main() {
    // Anonymous struct
    point := struct {
        X, Y int
    }{X: 10, Y: 20}
    fmt.Println(point)

    // Struct comparison (all fields must be comparable)
    type Point struct{ X, Y int }
    p1 := Point{1, 2}
    p2 := Point{1, 2}
    p3 := Point{3, 4}
    fmt.Println(p1 == p2) // true
    fmt.Println(p1 == p3) // false
}
```

---

### Q38. Implement a Stack using a struct.

```go
package main

import (
    "errors"
    "fmt"
)

type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, error) {
    var zero T
    if len(s.items) == 0 {
        return zero, errors.New("stack is empty")
    }
    top := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return top, nil
}

func (s *Stack[T]) Peek() (T, error) {
    var zero T
    if len(s.items) == 0 {
        return zero, errors.New("stack is empty")
    }
    return s.items[len(s.items)-1], nil
}

func main() {
    var s Stack[int]
    s.Push(1); s.Push(2); s.Push(3)
    v, _ := s.Pop()
    fmt.Println(v) // 3
    p, _ := s.Peek()
    fmt.Println(p) // 2
}
```

---

### Q39. Method sets and pointer vs value receivers.

```go
package main

import "fmt"

type Counter struct{ n int }

func (c Counter) Value() int    { return c.n }   // value receiver
func (c *Counter) Inc()         { c.n++ }         // pointer receiver

func main() {
    c := Counter{}
    c.Inc()    // Go auto-dereferences
    c.Inc()
    fmt.Println(c.Value()) // 2

    // Pointer method set includes value methods
    pc := &Counter{n: 10}
    pc.Inc()
    fmt.Println(pc.Value()) // 11
}
```

---

### Q40. Implement a linked list with structs.

```go
package main

import "fmt"

type Node struct {
    Val  int
    Next *Node
}

type LinkedList struct {
    Head *Node
}

func (l *LinkedList) Push(val int) {
    l.Head = &Node{Val: val, Next: l.Head}
}

func (l *LinkedList) Print() {
    for n := l.Head; n != nil; n = n.Next {
        fmt.Printf("%d -> ", n.Val)
    }
    fmt.Println("nil")
}

func main() {
    var ll LinkedList
    ll.Push(1); ll.Push(2); ll.Push(3)
    ll.Print() // 3 -> 2 -> 1 -> nil
}
```

---

## TOPIC 6: Interfaces (Q41–Q48)

---

### Q41. Define and implement an interface.

```go
package main

import (
    "fmt"
    "math"
)

type Shape interface {
    Area() float64
    Perimeter() float64
}

type Circle struct{ Radius float64 }
type Rectangle struct{ Width, Height float64 }

func (c Circle) Area() float64      { return math.Pi * c.Radius * c.Radius }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.Radius }

func (r Rectangle) Area() float64      { return r.Width * r.Height }
func (r Rectangle) Perimeter() float64 { return 2 * (r.Width + r.Height) }

func printShape(s Shape) {
    fmt.Printf("Area=%.2f Perimeter=%.2f\n", s.Area(), s.Perimeter())
}

func main() {
    printShape(Circle{5})
    printShape(Rectangle{4, 3})
}
```

---

### Q42. Empty interface `interface{}` and `any`.

```go
package main

import "fmt"

func describe(i interface{}) {
    fmt.Printf("type=%T value=%v\n", i, i)
}

func main() {
    describe(42)
    describe("hello")
    describe(true)
    describe([]int{1, 2, 3})

    // any is an alias for interface{}
    var x any = "gopher"
    fmt.Println(x)
}
```

---

### Q43. Interface composition.

```go
package main

import "fmt"

type Reader interface {
    Read() string
}

type Writer interface {
    Write(s string)
}

type ReadWriter interface {
    Reader
    Writer
}

type Buffer struct {
    data string
}

func (b *Buffer) Read() string     { return b.data }
func (b *Buffer) Write(s string)   { b.data += s }

func process(rw ReadWriter) {
    rw.Write("hello")
    rw.Write(" world")
    fmt.Println(rw.Read())
}

func main() {
    buf := &Buffer{}
    process(buf)
}
```

---

### Q44. Type assertion and type switch.

```go
package main

import "fmt"

type Animal interface{ Sound() string }

type Dog struct{}
type Cat struct{}

func (d Dog) Sound() string { return "woof" }
func (c Cat) Sound() string { return "meow" }

func identify(a Animal) {
    switch v := a.(type) {
    case Dog:
        fmt.Println("Dog says:", v.Sound())
    case Cat:
        fmt.Println("Cat says:", v.Sound())
    }

    // Safe type assertion
    if dog, ok := a.(Dog); ok {
        fmt.Println("It's a dog:", dog.Sound())
    }
}

func main() {
    identify(Dog{})
    identify(Cat{})
}
```

---

### Q45. Implement the `Stringer` interface.

```go
package main

import "fmt"

type Point struct{ X, Y float64 }

func (p Point) String() string {
    return fmt.Sprintf("(%.1f, %.1f)", p.X, p.Y)
}

type Color int

const (
    Red Color = iota
    Green
    Blue
)

func (c Color) String() string {
    return [...]string{"Red", "Green", "Blue"}[c]
}

func main() {
    p := Point{3.5, 4.2}
    fmt.Println(p)     // (3.5, 4.2)
    fmt.Println(Green) // Green
}
```

---

### Q46. Implement the `error` interface.

```go
package main

import "fmt"

type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error: field=%s message=%s", e.Field, e.Message)
}

func validateAge(age int) error {
    if age < 0 {
        return &ValidationError{Field: "age", Message: "must be non-negative"}
    }
    if age > 150 {
        return &ValidationError{Field: "age", Message: "unrealistic value"}
    }
    return nil
}

func main() {
    if err := validateAge(-1); err != nil {
        fmt.Println(err)
    }
    if err := validateAge(25); err == nil {
        fmt.Println("age is valid")
    }
}
```

---

### Q47. Interface as a dependency (dependency injection).

```go
package main

import "fmt"

type Logger interface {
    Log(msg string)
}

type ConsoleLogger struct{}
type SilentLogger struct{}

func (l ConsoleLogger) Log(msg string) { fmt.Println("[LOG]", msg) }
func (l SilentLogger) Log(msg string)  {} // no-op

type Service struct {
    logger Logger
}

func NewService(l Logger) *Service {
    return &Service{logger: l}
}

func (s *Service) Process() {
    s.logger.Log("processing started")
    // ... business logic
    s.logger.Log("processing done")
}

func main() {
    svc := NewService(ConsoleLogger{})
    svc.Process()
}
```

---

### Q48. Implicit interface satisfaction check at compile time.

```go
package main

import "io"

type MyWriter struct{}

func (w MyWriter) Write(p []byte) (int, error) {
    return len(p), nil
}

// Compile-time check: MyWriter implements io.Writer
var _ io.Writer = MyWriter{}

func main() {}
```

---

## TOPIC 7: Pointers (Q49–Q52)

---

### Q49. Pointer basics — address, dereference, nil check.

```go
package main

import "fmt"

func increment(n *int) {
    *n++
}

func main() {
    x := 42
    p := &x
    fmt.Println(*p) // 42
    *p = 100
    fmt.Println(x)  // 100

    increment(&x)
    fmt.Println(x)  // 101

    var np *int
    if np == nil {
        fmt.Println("pointer is nil")
    }
}
```

---

### Q50. `new` vs `make`.

```go
package main

import "fmt"

func main() {
    // new — allocates zeroed memory, returns pointer
    p := new(int)
    *p = 42
    fmt.Println(*p)

    // make — for slices, maps, channels (returns initialized value, not pointer)
    s := make([]int, 3, 5)
    m := make(map[string]int)
    ch := make(chan int, 2)

    s[0] = 10
    m["key"] = 99
    ch <- 1

    fmt.Println(s, m, <-ch)
}
```

---

### Q51. Pointer to struct — efficient passing.

```go
package main

import "fmt"

type BigStruct struct {
    data [1000]int
}

func processValue(b BigStruct) {
    b.data[0] = 999 // copy — original unchanged
}

func processPointer(b *BigStruct) {
    b.data[0] = 999 // direct — original changed
}

func main() {
    var s BigStruct
    processValue(s)
    fmt.Println(s.data[0]) // 0

    processPointer(&s)
    fmt.Println(s.data[0]) // 999
}
```

---

### Q52. Double pointer.

```go
package main

import "fmt"

func setPointer(pp **int, val int) {
    n := val
    *pp = &n
}

func main() {
    var p *int
    setPointer(&p, 100)
    fmt.Println(*p) // 100
}
```

---

## TOPIC 8: Error Handling (Q53–Q57)

---

### Q53. Error wrapping and unwrapping (`fmt.Errorf`, `errors.Is`, `errors.As`).

```go
package main

import (
    "errors"
    "fmt"
)

var ErrNotFound = errors.New("not found")

type DBError struct {
    Code    int
    Message string
}

func (e *DBError) Error() string {
    return fmt.Sprintf("db error %d: %s", e.Code, e.Message)
}

func getUser(id int) error {
    if id == 0 {
        return fmt.Errorf("getUser(%d): %w", id, ErrNotFound)
    }
    return fmt.Errorf("getUser(%d): %w", id, &DBError{Code: 500, Message: "connection failed"})
}

func main() {
    err := getUser(0)
    fmt.Println(errors.Is(err, ErrNotFound)) // true

    err2 := getUser(1)
    var dbErr *DBError
    if errors.As(err2, &dbErr) {
        fmt.Printf("DB error code: %d\n", dbErr.Code)
    }
}
```

---

### Q54. Sentinel errors pattern.

```go
package main

import (
    "errors"
    "fmt"
)

var (
    ErrInvalidInput = errors.New("invalid input")
    ErrUnauthorized = errors.New("unauthorized")
    ErrTimeout      = errors.New("timeout")
)

func processRequest(userID int, input string) error {
    if input == "" {
        return ErrInvalidInput
    }
    if userID == 0 {
        return ErrUnauthorized
    }
    return nil
}

func main() {
    err := processRequest(0, "data")
    switch {
    case errors.Is(err, ErrInvalidInput):
        fmt.Println("fix input")
    case errors.Is(err, ErrUnauthorized):
        fmt.Println("login required")
    default:
        fmt.Println("unknown error:", err)
    }
}
```

---

### Q55. Error handling in loops — collect all errors.

```go
package main

import (
    "fmt"
    "strings"
)

type MultiError []error

func (m MultiError) Error() string {
    msgs := make([]string, len(m))
    for i, e := range m {
        msgs[i] = e.Error()
    }
    return strings.Join(msgs, "; ")
}

func validateFields(fields map[string]string) error {
    var errs MultiError
    for field, value := range fields {
        if value == "" {
            errs = append(errs, fmt.Errorf("field %q is required", field))
        }
    }
    if len(errs) > 0 {
        return errs
    }
    return nil
}

func main() {
    err := validateFields(map[string]string{
        "name":  "",
        "email": "a@b.com",
        "phone": "",
    })
    if err != nil {
        fmt.Println(err)
    }
}
```

---

### Q56. Panic with custom message and recover.

```go
package main

import "fmt"

func mustPositive(n int) int {
    if n <= 0 {
        panic(fmt.Sprintf("expected positive, got %d", n))
    }
    return n
}

func safeMustPositive(n int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("%v", r)
        }
    }()
    result = mustPositive(n)
    return
}

func main() {
    v, err := safeMustPositive(5)
    fmt.Println(v, err)

    v, err = safeMustPositive(-1)
    fmt.Println(v, err)
}
```

---

### Q57. Idiomatic Go error handling with `errors.New` vs `fmt.Errorf`.

```go
package main

import (
    "errors"
    "fmt"
)

// Use errors.New for static messages
var ErrDivByZero = errors.New("division by zero")

// Use fmt.Errorf for dynamic context
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, fmt.Errorf("divide(%d, %d): %w", a, b, ErrDivByZero)
    }
    return a / b, nil
}

func main() {
    _, err := divide(10, 0)
    fmt.Println(err)
    fmt.Println(errors.Is(err, ErrDivByZero)) // true
}
```

---

## TOPIC 9: Goroutines & Concurrency (Q58–Q67)

---

### Q58. Launch goroutines with `go` keyword and `sync.WaitGroup`.

```go
package main

import (
    "fmt"
    "sync"
)

func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done()
    fmt.Printf("Worker %d starting\n", id)
    // simulate work
    fmt.Printf("Worker %d done\n", id)
}

func main() {
    var wg sync.WaitGroup
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go worker(i, &wg)
    }
    wg.Wait()
    fmt.Println("All workers done")
}
```

---

### Q59. Channels — send, receive, close, range.

```go
package main

import "fmt"

func producer(ch chan<- int, n int) {
    for i := 0; i < n; i++ {
        ch <- i
    }
    close(ch)
}

func main() {
    ch := make(chan int)
    go producer(ch, 5)

    for v := range ch {
        fmt.Println(v)
    }

    // Buffered channel
    bch := make(chan string, 3)
    bch <- "a"
    bch <- "b"
    bch <- "c"
    fmt.Println(<-bch, <-bch, <-bch)
}
```

---

### Q60. Select statement for multiplexing channels.

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(100 * time.Millisecond)
        ch1 <- "from ch1"
    }()
    go func() {
        time.Sleep(200 * time.Millisecond)
        ch2 <- "from ch2"
    }()

    for i := 0; i < 2; i++ {
        select {
        case msg := <-ch1:
            fmt.Println(msg)
        case msg := <-ch2:
            fmt.Println(msg)
        }
    }
}
```

---

### Q61. `sync.Mutex` for race condition protection.

```go
package main

import (
    "fmt"
    "sync"
)

type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.count
}

func main() {
    c := &SafeCounter{}
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            c.Inc()
        }()
    }
    wg.Wait()
    fmt.Println(c.Value()) // always 1000
}
```

---

### Q62. `sync.RWMutex` for read-heavy workloads.

```go
package main

import (
    "fmt"
    "sync"
)

type Cache struct {
    mu    sync.RWMutex
    items map[string]string
}

func (c *Cache) Set(k, v string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[k] = v
}

func (c *Cache) Get(k string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    v, ok := c.items[k]
    return v, ok
}

func main() {
    cache := &Cache{items: make(map[string]string)}
    cache.Set("lang", "Go")
    v, _ := cache.Get("lang")
    fmt.Println(v)
}
```

---

### Q63. Pipeline pattern with goroutines.

```go
package main

import "fmt"

func gen(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

func main() {
    for v := range square(square(gen(1, 2, 3, 4))) {
        fmt.Println(v) // 1 16 81 256
    }
}
```

---

### Q64. Done channel pattern for cancellation.

```go
package main

import (
    "fmt"
    "time"
)

func doWork(done <-chan struct{}) {
    for {
        select {
        case <-done:
            fmt.Println("worker stopped")
            return
        default:
            fmt.Println("working...")
            time.Sleep(200 * time.Millisecond)
        }
    }
}

func main() {
    done := make(chan struct{})
    go doWork(done)
    time.Sleep(600 * time.Millisecond)
    close(done)
    time.Sleep(100 * time.Millisecond)
}
```

---

### Q65. Fan-out and fan-in patterns.

```go
package main

import (
    "fmt"
    "sync"
)

func merge(cs ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    out := make(chan int)
    output := func(c <-chan int) {
        for n := range c {
            out <- n
        }
        wg.Done()
    }
    wg.Add(len(cs))
    for _, c := range cs {
        go output(c)
    }
    go func() { wg.Wait(); close(out) }()
    return out
}

func fanOut(in <-chan int, n int) []<-chan int {
    outs := make([]<-chan int, n)
    for i := range outs {
        ch := make(chan int)
        outs[i] = ch
        go func(out chan<- int) {
            for v := range in {
                out <- v * 2
            }
            close(out)
        }(ch)
    }
    return outs
}

func main() {
    in := make(chan int, 5)
    for i := 1; i <= 5; i++ { in <- i }
    close(in)

    workers := fanOut(in, 2)
    for v := range merge(workers...) {
        fmt.Println(v)
    }
}
```

---

### Q66. `sync.Once` for one-time initialization.

```go
package main

import (
    "fmt"
    "sync"
)

type Singleton struct{ value int }

var (
    instance *Singleton
    once     sync.Once
)

func GetInstance() *Singleton {
    once.Do(func() {
        instance = &Singleton{value: 42}
        fmt.Println("Singleton created")
    })
    return instance
}

func main() {
    var wg sync.WaitGroup
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            s := GetInstance()
            fmt.Println(s.value)
        }()
    }
    wg.Wait()
}
```

---

### Q67. `context` for timeout and cancellation.

```go
package main

import (
    "context"
    "fmt"
    "time"
)

func fetchData(ctx context.Context) error {
    select {
    case <-time.After(500 * time.Millisecond):
        fmt.Println("data fetched")
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 300*time.Millisecond)
    defer cancel()

    if err := fetchData(ctx); err != nil {
        fmt.Println("error:", err) // context deadline exceeded
    }
}
```

---

## TOPIC 10: Strings & Runes (Q68–Q72)

---

### Q68. String operations — builder, split, join, replace.

```go
package main

import (
    "fmt"
    "strings"
)

func main() {
    s := "Hello, World!"
    fmt.Println(strings.ToUpper(s))
    fmt.Println(strings.Contains(s, "World"))
    fmt.Println(strings.Replace(s, "World", "Go", 1))
    fmt.Println(strings.Split("a,b,c", ","))
    fmt.Println(strings.Join([]string{"go", "is", "fun"}, " "))
    fmt.Println(strings.TrimSpace("  hello  "))
    fmt.Println(strings.HasPrefix(s, "Hello"))
    fmt.Println(strings.Count(s, "l"))
}
```

---

### Q69. Rune iteration and Unicode handling.

```go
package main

import (
    "fmt"
    "unicode/utf8"
)

func main() {
    s := "Hello, 世界"

    fmt.Println("bytes:", len(s))
    fmt.Println("runes:", utf8.RuneCountInString(s))

    for i, r := range s {
        fmt.Printf("index=%d rune=%c code=%d\n", i, r, r)
    }

    // Reverse a string correctly
    runes := []rune(s)
    for l, r := 0, len(runes)-1; l < r; l, r = l+1, r-1 {
        runes[l], runes[r] = runes[r], runes[l]
    }
    fmt.Println(string(runes))
}
```

---

### Q70. `strings.Builder` for efficient string concatenation.

```go
package main

import (
    "fmt"
    "strings"
)

func buildCSV(records [][]string) string {
    var sb strings.Builder
    for _, row := range records {
        sb.WriteString(strings.Join(row, ","))
        sb.WriteByte('\n')
    }
    return sb.String()
}

func main() {
    data := [][]string{
        {"name", "age", "city"},
        {"Alice", "25", "NYC"},
        {"Bob", "30", "LA"},
    }
    fmt.Print(buildCSV(data))
}
```

---

### Q71. Regular expressions with `regexp` package.

```go
package main

import (
    "fmt"
    "regexp"
)

func main() {
    // Compile pattern
    emailRe := regexp.MustCompile(`^[a-zA-Z0-9._%+\-]+@[a-zA-Z0-9.\-]+\.[a-zA-Z]{2,}$`)

    emails := []string{"user@example.com", "invalid.email", "a@b.co"}
    for _, e := range emails {
        fmt.Printf("%-20s valid=%v\n", e, emailRe.MatchString(e))
    }

    // Find and replace
    re := regexp.MustCompile(`\d+`)
    result := re.ReplaceAllString("foo123bar456", "NUM")
    fmt.Println(result) // fooNUMbarNUM

    // Find all matches
    matches := re.FindAllString("10 apples and 3 bananas", -1)
    fmt.Println(matches)
}
```

---

### Q72. `strconv` — convert between strings and other types.

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    // int <-> string
    n := 42
    s := strconv.Itoa(n)
    fmt.Printf("%T %v\n", s, s)

    n2, err := strconv.Atoi("123")
    fmt.Println(n2, err)

    // float <-> string
    f, _ := strconv.ParseFloat("3.14", 64)
    fs := strconv.FormatFloat(f, 'f', 2, 64)
    fmt.Println(f, fs)

    // bool <-> string
    b, _ := strconv.ParseBool("true")
    fmt.Println(b, strconv.FormatBool(b))
}
```

---

## TOPIC 11: File I/O & OS (Q73–Q76)

---

### Q73. Read and write files.

```go
package main

import (
    "bufio"
    "fmt"
    "os"
    "strings"
)

func main() {
    // Write file
    content := "Hello, Go!\nLine two\nLine three\n"
    err := os.WriteFile("test.txt", []byte(content), 0644)
    if err != nil { panic(err) }

    // Read entire file
    data, err := os.ReadFile("test.txt")
    if err != nil { panic(err) }
    fmt.Println(string(data))

    // Read line by line
    f, _ := os.Open("test.txt")
    defer f.Close()

    scanner := bufio.NewScanner(f)
    for scanner.Scan() {
        line := strings.TrimSpace(scanner.Text())
        fmt.Println(">>", line)
    }

    os.Remove("test.txt")
}
```

---

### Q74. Working with directories and file info.

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    // Create directory
    os.MkdirAll("tmpdir/subdir", 0755)

    // Write a file inside
    os.WriteFile("tmpdir/hello.txt", []byte("hi"), 0644)

    // List directory
    entries, _ := os.ReadDir("tmpdir")
    for _, e := range entries {
        info, _ := e.Info()
        fmt.Printf("%-20s dir=%-5v size=%d\n", e.Name(), e.IsDir(), info.Size())
    }

    // Stat
    info, _ := os.Stat("tmpdir/hello.txt")
    fmt.Println("ModTime:", info.ModTime().Format("2006-01-02"))

    // Cleanup
    os.RemoveAll("tmpdir")
}
```

---

### Q75. Command-line arguments and environment variables.

```go
package main

import (
    "fmt"
    "os"
    "strconv"
)

func main() {
    // os.Args[0] is the program name
    args := os.Args[1:]
    if len(args) > 0 {
        n, err := strconv.Atoi(args[0])
        if err == nil {
            fmt.Println("Double:", n*2)
        }
    }

    // Environment variables
    home := os.Getenv("HOME")
    fmt.Println("HOME:", home)

    os.Setenv("MY_VAR", "hello_go")
    fmt.Println("MY_VAR:", os.Getenv("MY_VAR"))
}
```

---

### Q76. CSV reading and writing.

```go
package main

import (
    "encoding/csv"
    "fmt"
    "os"
    "strings"
)

func main() {
    // Write CSV
    f, _ := os.Create("data.csv")
    w := csv.NewWriter(f)
    records := [][]string{
        {"Name", "Age"},
        {"Alice", "25"},
        {"Bob", "30"},
    }
    w.WriteAll(records)
    f.Close()

    // Read CSV
    f2, _ := os.Open("data.csv")
    r := csv.NewReader(f2)
    all, _ := r.ReadAll()
    f2.Close()

    for _, row := range all {
        fmt.Println(strings.Join(row, " | "))
    }
    os.Remove("data.csv")
}
```

---

## TOPIC 12: Generics (Q77–Q80)

---

### Q77. Generic function with type constraints.

```go
package main

import (
    "fmt"
    "golang.org/x/exp/constraints"
)

// Using built-in comparable and any
func Contains[T comparable](slice []T, item T) bool {
    for _, v := range slice {
        if v == item {
            return true
        }
    }
    return false
}

func Map[T, U any](slice []T, f func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = f(v)
    }
    return result
}

func main() {
    fmt.Println(Contains([]int{1, 2, 3}, 2))
    fmt.Println(Contains([]string{"a", "b"}, "c"))

    doubled := Map([]int{1, 2, 3}, func(n int) int { return n * 2 })
    fmt.Println(doubled)

    strs := Map([]int{1, 2, 3}, func(n int) string {
        return fmt.Sprintf("item%d", n)
    })
    fmt.Println(strs)
}
```
> *Note: `constraints` package from `golang.org/x/exp`; use built-in `comparable`/`any` for standard lib.*

---

### Q78. Generic data structure — generic Queue.

```go
package main

import (
    "errors"
    "fmt"
)

type Queue[T any] struct {
    items []T
}

func (q *Queue[T]) Enqueue(v T) {
    q.items = append(q.items, v)
}

func (q *Queue[T]) Dequeue() (T, error) {
    var zero T
    if len(q.items) == 0 {
        return zero, errors.New("queue empty")
    }
    v := q.items[0]
    q.items = q.items[1:]
    return v, nil
}

func (q *Queue[T]) Size() int { return len(q.items) }

func main() {
    var q Queue[string]
    q.Enqueue("first")
    q.Enqueue("second")
    v, _ := q.Dequeue()
    fmt.Println(v, q.Size())
}
```

---

### Q79. Custom type constraint with `~` (union types).

```go
package main

import "fmt"

type Number interface {
    ~int | ~int32 | ~int64 | ~float32 | ~float64
}

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums {
        total += n
    }
    return total
}

func Min[T Number](a, b T) T {
    if a < b { return a }
    return b
}

func main() {
    fmt.Println(Sum([]int{1, 2, 3, 4}))           // 10
    fmt.Println(Sum([]float64{1.1, 2.2, 3.3}))    // 6.6
    fmt.Println(Min(3.14, 2.71))                    // 2.71
}
```

---

### Q80. Generic binary search.

```go
package main

import (
    "cmp"
    "fmt"
    "sort"
)

func BinarySearch[T cmp.Ordered](sorted []T, target T) int {
    lo, hi := 0, len(sorted)-1
    for lo <= hi {
        mid := (lo + hi) / 2
        switch cmp.Compare(sorted[mid], target) {
        case 0:
            return mid
        case -1:
            lo = mid + 1
        case 1:
            hi = mid - 1
        }
    }
    return -1
}

func main() {
    nums := []int{1, 3, 5, 7, 9, 11}
    sort.Ints(nums)
    fmt.Println(BinarySearch(nums, 7))  // 3
    fmt.Println(BinarySearch(nums, 6))  // -1

    words := []string{"apple", "banana", "cherry", "date"}
    sort.Strings(words)
    fmt.Println(BinarySearch(words, "cherry")) // 2
}
```

---

## TOPIC 13: Packages & Modules (Q81–Q84)

---

### Q81. Package initialization and visibility rules.

```go
// File: mathutil/mathutil.go
package mathutil

// Exported (uppercase)
func Add(a, b int) int { return a + b }

// Unexported (lowercase)
func square(n int) int { return n * n }

// Exported function using unexported helper
func SumOfSquares(a, b int) int {
    return square(a) + square(b)
}
```

```go
// File: main.go
package main

import (
    "fmt"
    "yourmodule/mathutil"
)

func main() {
    fmt.Println(mathutil.Add(3, 4))
    fmt.Println(mathutil.SumOfSquares(3, 4))
    // mathutil.square(5) → ERROR: not exported
}
```

---

### Q82. Using `go.mod` and importing third-party packages.

```
# Initialize module
go mod init myapp

# Add a dependency
go get github.com/fatih/color

# go.mod example:
module myapp

go 1.21

require github.com/fatih/color v1.16.0
```

```go
package main

import "github.com/fatih/color"

func main() {
    color.Green("Hello, colorful Go!")
    color.Red("This is red")
}
```

---

### Q83. Internal packages — restrict usage.

```
myapp/
  internal/
    config/
      config.go   ← only myapp/* can import this
  cmd/
    main.go       ← can import internal/config
  other/          ← CANNOT import internal/config
```

```go
// internal/config/config.go
package config

var AppName = "MyApp"

// cmd/main.go
package main

import (
    "fmt"
    "myapp/internal/config"
)

func main() {
    fmt.Println(config.AppName)
}
```

---

### Q84. Build tags / build constraints.

```go
//go:build linux

package main

import "fmt"

func platformInfo() string {
    return "running on Linux"
}

func main() {
    fmt.Println(platformInfo())
}
```

```bash
# Build only for Linux:
GOOS=linux go build -o app_linux main.go

# Build tags for feature flags:
go build -tags "debug" .
```

---

## TOPIC 14: Testing (Q85–Q89)

---

### Q85. Table-driven unit tests.

```go
// add.go
package calc

func Add(a, b int) int { return a + b }

// add_test.go
package calc

import "testing"

func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positives", 2, 3, 5},
        {"negatives", -1, -1, -2},
        {"zero", 0, 0, 0},
        {"mixed", -3, 5, 2},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)
            if got != tt.expected {
                t.Errorf("Add(%d,%d) = %d; want %d", tt.a, tt.b, got, tt.expected)
            }
        })
    }
}
```

---

### Q86. Benchmark tests.

```go
// fib_test.go
package fib

import "testing"

func Fib(n int) int {
    if n <= 1 { return n }
    return Fib(n-1) + Fib(n-2)
}

func BenchmarkFib20(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Fib(20)
    }
}

// Run: go test -bench=. -benchmem
```

---

### Q87. Mocking interfaces in tests.

```go
package service

import "testing"

type EmailSender interface {
    Send(to, subject, body string) error
}

type MockEmailSender struct {
    SentCount int
    LastTo    string
}

func (m *MockEmailSender) Send(to, subject, body string) error {
    m.SentCount++
    m.LastTo = to
    return nil
}

type UserService struct {
    mailer EmailSender
}

func (s *UserService) Register(email string) error {
    return s.mailer.Send(email, "Welcome!", "Thanks for signing up.")
}

func TestRegister(t *testing.T) {
    mock := &MockEmailSender{}
    svc := &UserService{mailer: mock}
    svc.Register("user@example.com")

    if mock.SentCount != 1 {
        t.Errorf("expected 1 email, got %d", mock.SentCount)
    }
    if mock.LastTo != "user@example.com" {
        t.Errorf("unexpected recipient: %s", mock.LastTo)
    }
}
```

---

### Q88. Example functions (documentation tests).

```go
package stringutil

import (
    "fmt"
    "strings"
)

func Reverse(s string) string {
    r := []rune(s)
    for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
        r[i], r[j] = r[j], r[i]
    }
    return string(r)
}

// Example function — appears in godoc AND runs as a test
func ExampleReverse() {
    fmt.Println(Reverse("hello"))
    fmt.Println(Reverse("Go"))
    // Output:
    // olleh
    // oG
}
```

---

### Q89. Test helpers and `t.Helper()`.

```go
package calculator_test

import "testing"

func assertEqual(t *testing.T, got, want int) {
    t.Helper() // marks this as a helper, line numbers point to caller
    if got != want {
        t.Errorf("got %d, want %d", got, want)
    }
}

func TestMultiply(t *testing.T) {
    assertEqual(t, 3*4, 12)
    assertEqual(t, 0*5, 0)
    assertEqual(t, -2*3, -6)
}
```

---

## TOPIC 15: Advanced Patterns (Q90–Q100)

---

### Q90. `encoding/json` — custom marshaling.

```go
package main

import (
    "encoding/json"
    "fmt"
    "time"
)

type Event struct {
    Name      string    `json:"name"`
    CreatedAt time.Time `json:"created_at"`
}

func (e Event) MarshalJSON() ([]byte, error) {
    type Alias Event
    return json.Marshal(&struct {
        Alias
        CreatedAt string `json:"created_at"`
    }{
        Alias:     Alias(e),
        CreatedAt: e.CreatedAt.Format("2006-01-02"),
    })
}

func main() {
    e := Event{Name: "Gopher Con", CreatedAt: time.Now()}
    data, _ := json.Marshal(e)
    fmt.Println(string(data))
}
```

---

### Q91. `http` server and handler.

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
)

type Response struct {
    Message string `json:"message"`
}

func helloHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    name := r.URL.Query().Get("name")
    if name == "" { name = "World" }
    json.NewEncoder(w).Encode(Response{Message: fmt.Sprintf("Hello, %s!", name)})
}

func main() {
    http.HandleFunc("/hello", helloHandler)
    fmt.Println("Server at :8080")
    http.ListenAndServe(":8080", nil)
}
// curl "http://localhost:8080/hello?name=Gopher"
```

---

### Q92. `http` client with timeout.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "time"
)

func fetch(url string) (string, error) {
    client := &http.Client{Timeout: 5 * time.Second}
    resp, err := client.Get(url)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()
    body, _ := io.ReadAll(resp.Body)
    return string(body[:min(len(body), 200)]), nil
}

func min(a, b int) int {
    if a < b { return a }
    return b
}

func main() {
    body, err := fetch("https://httpbin.org/get")
    if err != nil {
        fmt.Println("error:", err)
        return
    }
    fmt.Println(body)
}
```

---

### Q93. `sync.Pool` for object reuse.

```go
package main

import (
    "fmt"
    "sync"
    "strings"
)

var builderPool = sync.Pool{
    New: func() interface{} {
        return &strings.Builder{}
    },
}

func buildString(parts []string) string {
    sb := builderPool.Get().(*strings.Builder)
    sb.Reset()
    defer builderPool.Put(sb)

    for _, p := range parts {
        sb.WriteString(p)
    }
    return sb.String()
}

func main() {
    result := buildString([]string{"Hello", ", ", "Go", "!"})
    fmt.Println(result)
}
```

---

### Q94. `atomic` operations for lock-free counters.

```go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
)

func main() {
    var counter int64
    var wg sync.WaitGroup

    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            atomic.AddInt64(&counter, 1)
        }()
    }
    wg.Wait()
    fmt.Println(atomic.LoadInt64(&counter)) // always 1000
}
```

---

### Q95. Reflection — inspect types at runtime.

```go
package main

import (
    "fmt"
    "reflect"
)

type Person struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func inspect(v interface{}) {
    t := reflect.TypeOf(v)
    val := reflect.ValueOf(v)

    fmt.Printf("Type: %s\n", t.Name())
    for i := 0; i < t.NumField(); i++ {
        field := t.Field(i)
        value := val.Field(i)
        fmt.Printf("  %s (%s) = %v, tag=%q\n",
            field.Name, field.Type, value, field.Tag.Get("json"))
    }
}

func main() {
    inspect(Person{Name: "Alice", Age: 30})
}
```

---

### Q96. `embed` package — embed files at compile time.

```go
package main

import (
    _ "embed"
    "fmt"
)

//go:embed README.md
var readmeContent string

//go:embed config.json
var configBytes []byte

func main() {
    fmt.Println(readmeContent[:100]) // first 100 chars
    fmt.Printf("Config size: %d bytes\n", len(configBytes))
}
```

---

### Q97. Worker pool pattern.

```go
package main

import (
    "fmt"
    "sync"
)

type Job struct{ ID int }
type Result struct{ JobID, Square int }

func worker(id int, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup) {
    defer wg.Done()
    for j := range jobs {
        results <- Result{j.ID, j.ID * j.ID}
    }
}

func main() {
    const numWorkers, numJobs = 3, 10
    jobs := make(chan Job, numJobs)
    results := make(chan Result, numJobs)

    var wg sync.WaitGroup
    for i := 1; i <= numWorkers; i++ {
        wg.Add(1)
        go worker(i, jobs, results, &wg)
    }

    for i := 1; i <= numJobs; i++ {
        jobs <- Job{i}
    }
    close(jobs)

    go func() { wg.Wait(); close(results) }()

    for r := range results {
        fmt.Printf("job=%d result=%d\n", r.JobID, r.Square)
    }
}
```

---

### Q98. Rate limiter using a ticker channel.

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    requests := make(chan int, 10)
    for i := 1; i <= 5; i++ {
        requests <- i
    }
    close(requests)

    limiter := time.Tick(100 * time.Millisecond)

    for req := range requests {
        <-limiter
        fmt.Println("request", req, "at", time.Now().Format("15:04:05.000"))
    }
}
```

---

### Q99. Middleware pattern for `http.Handler`.

```go
package main

import (
    "fmt"
    "log"
    "net/http"
    "time"
)

type Middleware func(http.Handler) http.Handler

func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

func auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("X-Token") != "secret" {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        next.ServeHTTP(w, r)
    })
}

func chain(h http.Handler, middlewares ...Middleware) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        h = middlewares[i](h)
    }
    return h
}

func main() {
    hello := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello!")
    })

    http.Handle("/", chain(hello, logging, auth))
    http.ListenAndServe(":8080", nil)
}
```

---

### Q100. Context with values and request-scoped data.

```go
package main

import (
    "context"
    "fmt"
)

type contextKey string

const requestIDKey contextKey = "requestID"
const userIDKey contextKey = "userID"

func withRequestID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, requestIDKey, id)
}

func withUserID(ctx context.Context, id int) context.Context {
    return context.WithValue(ctx, userIDKey, id)
}

func processRequest(ctx context.Context) {
    reqID, _ := ctx.Value(requestIDKey).(string)
    userID, _ := ctx.Value(userIDKey).(int)
    fmt.Printf("Processing request=%s for user=%d\n", reqID, userID)
}

func main() {
    ctx := context.Background()
    ctx = withRequestID(ctx, "req-abc-123")
    ctx = withUserID(ctx, 42)
    processRequest(ctx)
}
```

---

## Summary Table

| Topic | Questions |
|-------|-----------|
| Variables, Constants & Types | Q1–Q8 |
| Control Flow | Q9–Q15 |
| Functions | Q16–Q23 |
| Arrays, Slices & Maps | Q24–Q32 |
| Structs & Methods | Q33–Q40 |
| Interfaces | Q41–Q48 |
| Pointers | Q49–Q52 |
| Error Handling | Q53–Q57 |
| Goroutines & Concurrency | Q58–Q67 |
| Strings & Runes | Q68–Q72 |
| File I/O & OS | Q73–Q76 |
| Generics | Q77–Q80 |
| Packages & Modules | Q81–Q84 |
| Testing | Q85–Q89 |
| Advanced Patterns | Q90–Q100 |
