Write locks the store before executing f. After f was executed, the store gets unlocked.


```go
func Write[S Store, R any](s Store, f func(s Store) R) R
```

