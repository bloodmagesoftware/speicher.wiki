Same as Read but f returns an error.


```go
func ReadE[S Store, R any](s Store, f func(s Store) (R, error)) (R, error)
```

