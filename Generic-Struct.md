# Write

For generic struct provider 

```golang
var pair = generic.
    Struct("pair").
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
first T1
second T2
`)

var pairNew = generic.
    Func("pairNew() pair<T1, T2>").
    UseStruct(pair).
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
{{ $pair := gen "pair" "T1" .T1 "T2" .T2 }}
return $pair{}
`)
```

```golang
var pairSetFirst = generic.
    Func("pairSetFirst(pair *pair<T1, T2>, val T1)").
    UseStruct(pair).
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
pair.first = val
`)
```

```golang
var pairGetFirst = generic.
    Func("pairSetFirst(pair *pair<T1, T2>) T1").
    UseStruct(pair).
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
return pair.first
`)
```

# Use

For generic struct user

