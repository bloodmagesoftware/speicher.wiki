Read locks the store before executing f. After f was executed, the store gets unlocked.


```go
func Read[S Store, R any](s Store, f func(s Store) R) R
```

