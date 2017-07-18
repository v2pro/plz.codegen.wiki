# Write

For generic struct provider 

```golang
generic.Struct("pair").
    Params("T1", "type for first element", "T2", "type for second element").
    Body(`
first T1
second T2
`)
```