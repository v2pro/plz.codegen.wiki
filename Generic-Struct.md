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

var newPair = generic.
    Func("newPair() pair<T1, T2>").
    UseStruct(pair).
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
{{ $pair := gen "pair" "T1" .T1 "T2" .T2 }}
return $pair{}
`)
```

# Use

For generic struct user

