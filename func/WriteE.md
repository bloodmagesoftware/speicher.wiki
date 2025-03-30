Same as Write but f returns an error.


```go
func WriteE[S Store, R any](s Store, f func(s Store) (R, error)) (R, error)
```

