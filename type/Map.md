Map is a thread-safe key-value data store interface that provides basic
CRUD operations, predicate-based search, and iteration functionality.


## Methods

### Delete

Delete removes the element associated with the given key.


```go
func Delete(key string)
```

### Find

Find searches for an element that satisfies the given predicate.
It returns the found value and a boolean indicating if a match was found.


```go
func Find(func(T) bool) (value T, found bool)
```

### FindAll

FindAll retrieves all elements that satisfy the given predicate.
It returns a slice containing all matching elements.


```go
func FindAll(func(T) bool) (values []T)
```

### Get

Get retrieves an element associated with the given key.
It returns the value and a boolean indicating whether the key exists.


```go
func Get(key string) (T, bool)
```

### Has

Has checks if an element with the given key exists in the data store.
It returns true if the key exists.


```go
func Has(key string) bool
```

### Iterate

Iterate iterates over the Map and calls the provided function for each element.


```go
func Iterate(yield func(key string, value T) bool)
```

### Lock

Lock acquires the write lock for the data store to allow safe updates.
Don't forget to use Unlock when you are done.


```go
func Lock()
```

### Overwrite

Overwrite replaces the entire data store with the provided map.


```go
func Overwrite(map[string]T)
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

### RangeKV

RangeKV returns a read-only channel that emits key-value pair elements
(as MapRangeEl) from the data store, along with a cancellation function
to terminate the iteration when desired.

Deprecated: use Iterate if you need to iterate over the entire data store.


```go
func RangeKV() (<-chan MapRangeEl[T], func())
```

### RangeV

RangeV returns a read-only channel that emits only the values stored in the
data store, along with a cancellation function to terminate the iteration.

Deprecated: use Iterate if you need to iterate over the entire data store.


```go
func RangeV() (<-chan T, func())
```

### Save

Save persists the current state of the data store.
It returns an error if the save operation fails.


```go
func Save() error
```

### Set

Set adds or updates the element associated with the given key.
If the key already exists, its value is overwritten.


```go
func Set(key string, value T)
```

### Unlock

Unlock releases the write lock for the data store.


```go
func Unlock()
```

