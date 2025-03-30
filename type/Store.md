## Methods

### Lock

Lock acquires the write lock for the data store to allow safe updates.
Don't forget to use Unlock when you are done.


```go
func Lock()
```

### RLock

RLock acquires the read lock for the data store to allow safe reading.
Don't forget to use RUnlock when you are done.


```go
func RLock()
```

### RUnlock

RUnlock releases the read lock for the data store.


```go
func RUnlock()
```

### Unlock

Unlock releases the write lock for the data store.


```go
func Unlock()
```

