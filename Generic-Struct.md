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

Pair.
    Func("New() pair<T1, T2>").
    Body(`
return $structName{}
`)

Pair.
    Func("SetFirst(pair *pair<T1, T2>, val T1)").
    Body(`
pair.first = val
`)

Pair.
    Func("GetFirst(pair *pair<T1, T2>) T1").
    Body(`
return pair.first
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