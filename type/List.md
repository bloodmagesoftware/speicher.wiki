List is a thread-safe list data store interface that provides basic
CRUD operations, predicate-based search, and iteration functionality.


## Methods

### Append

Append adds the provided value to the end of the List.


```go
func Append(value T)
```

### AppendUnique

AppendUnique adds the provided value to the List only if no existing element is equal to it,
based on the supplied equality function. It returns true if the value was added,
and false otherwise.


```go
func AppendUnique(value T, equal func(a, b T) bool) bool
```

### Find

Find traverses the List and returns the first element that satisfies the provided predicate function.
If no element is found, the bool result will be false.


```go
func Find(func(T) bool) (value T, found bool)
```

### FindAll

FindAll returns all elements in the List that satisfy the provided predicate function.
If no elements match, it returns an empty slice.


```go
func FindAll(func(T) bool) (values []T)
```

### Get

Get returns the value at a given index of the List and a bool that indicates whether the index exists or not.
If no element is found, the bool result will be false.


```go
func Get(index int) (T, bool)
```

### Iterate

Iterate iterates over the List and calls the provided function for each element.


```go
func Iterate(yield func(v T) bool)
```

### Len

Len returns the number of elements currently in the List.


```go
func Len() int
```

### Lock

Lock acquires an exclusive lock on the List to ensure thread-safe operations.
Don't forget to use Unlock when you are done.


```go
func Lock()
```

### Overwrite

Overwrite replaces the entire List with the data provided in the slice.


```go
func Overwrite([]T)
```

### RLock

RLock acquires a read lock on the List to allow concurrent read operations.
Don't forget to use RUnlock when you are done.


```go
func RLock()
```

### RUnlock

RUnlock releases the read lock acquired with RLock.


```go
func RUnlock()
```

### Range

Range returns a read-only channel through which the elements of the List can be iterated.
It also returns a cancel function to stop the iteration process if needed.

Deprecated: use Iterate if you need to iterate over the entire data store.


```go
func Range() (<-chan T, func())
```

### Save

Save persists the current state of the List to its underlying data store.
It returns an error if the operation fails.


```go
func Save() error
```

### Set

Set assigns the provided value to the element at the specified index.
If the index is out of bounds, it returns an error.


```go
func Set(index int, value T) error
```

### Unlock

Unlock releases the exclusive lock previously acquired with Lock.


```go
func Unlock()
```

