# Define

```golang
import "github.com/v2pro/wombat/generic"
var F = generic.Func("cmpSimpleValue(obj1 T, obj2 T) int").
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