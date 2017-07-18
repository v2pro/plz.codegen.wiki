# Write

For generic struct provider 

```golang
package collection

var Pair = generic.
    Struct("pair").
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
first T1
second T2
`)

Pair.Func("New() S").
    Body(`
return &$structName{}
`)

Pair.Func("SetFirst(val T1)").
    Body(`
self.first = val
`)

Pair.Func("GetFirst() T1").
    Body(`
return self.first
`)
```

# Use

For generic struct user

```golang
type IntStringPair interface {
    GetFirst() int
    SetFirst(val int)
    GetSecond() string
    SetSecond(val string)
}
pair := generic.New(collection.Pair, new(IntStringPair), 
    "T1", generic.Int, 
    "T2", generic.String).(IntStringPair)
pair.GetFirst() // 0
pair.SetFirst(1)
pair.GetFirst() // 1
```