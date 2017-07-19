# Write

For generic struct provider 

```golang
package collection

var pair = generic.
    Struct("pair").
    Params("I", "interface of the typed pair").
    Body(`
{{ $T1 := .I | method "GetFirst" | returnType }}
{{ $T2 := .I | method "GetSecond" | returnType }}
first {{ $T1 }}
second {{ $T2 }}
}
`)

pair.Func("SetFirst(val T1)").
    Body(`
self.first = val
`)

pair.Func("GetFirst() T1").
    Body(`
return self.first
`)

var NewPair = generic.
    Func("NewPair() I").
    Params("I", "interface of the typed pair").
    UseStruct(pair, "I", ".I").
    Body(`
return &{{ .pair }}{}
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
newPair := generic.Expand(collection.NewPair, 
    "I", reflect.TypeOf(new(IntStringPair)).Elem()).
    (func() IntStringPair)
pair := newPair()
pair.GetFirst() // 0
pair.SetFirst(1)
pair.GetFirst() // 1
```