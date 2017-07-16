# Write Generic Function

For generic function provider

```golang
package compare
import "github.com/v2pro/wombat/generic"

var SimpleValue = generic.Func("CompareSimpleValue(obj1 T, obj2 T) int").
    Params("T", "the type of value to compare").
    Body(`
if obj1 < obj2 {
    return -1
} else if (obj1 == obj2) {
    return 0
} else {
    return 1
}')
```

# Use Generic Function

For generic function users, you will need to expand generic function to several normal functions by different template arguments. 

## Declare & Expand

```golang
import "github.com/v2pro/wombat/generic"

func init() {
    generic.Declare(compare.SimpleValue, "T", generic.Float32)
}

func MyFunction() {
     compareSimpleValue := generic.Expand(compare.SimpleValue, "T", generic.Float32).
       (func(float32, float32) int)
     compareSimpleValue(2.5, 3.6)
}
```

If dynamic compilation is acceptable (running `go build` in production environment), you can use `generic.Expand` without `generic.Declare` first.