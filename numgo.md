# Proposal: `numgo+` Basing on Go+

Go+ provides simplified Go syntax that is a good basis of data science, upon
which, I propose to have a project `numgo+` just like `numpy` built upon Python.

| numpy  | Python |
|--------|--------|
| numgo+ | Go+    |

In short, I hope that Go+ can well support external data-types, which, should be
straight-forward basing on the current code structure.  Then, we need `numgo+`
to provide a basic type `numgoplus.ndarray`, just like `numpy.ndarray`.

I hope the two projects `numgo+` and `goplus` can help each other to form a
solid foundation of data science.  I believe this could be a better platform
than Python and `numpy`, because

- Go+ is compiled, whcih implies higher runtime efficiency.
- Go+, like Go, is strongly and statically typed, which means less error-prone
  at runtime.
- Go+, inherits the syntax from Go, is strict, which means usually there is only
  one way to implementing an idea -- comparing to Python that you can write a
  dozens of different code snippet that all implement the same idea.  Such
  strict syntax makes codebases inherit and tolerance to a bunch of contributors
  who have various background and skill levels.

## API Compatibility

To realize the above hopes, we want the API of `numgo+` as compatible as
possible as that of `numpy`.  This goal might be useful to guide the syntax and
feature evolution of Go+.

### Array creation

<table><tr><td>

```python
import numpy as np
a = np.arange(15).reshape(3, 5)
print(a)
# array([[ 0,  1,  2,  3,  4],
#        [ 5,  6,  7,  8,  9],
#        [10, 11, 12, 13, 14]])
print(a.shape) # (3, 5)
print(a.ndim)  # 2
print(a.dtype.name) # 'int64'
print(a.itemsize) # 8
print(a.size) # 15
print(type(a)) # <class 'numpy.ndarray'>
b = np.array([6, 7, 8])
print(b)
# array([6, 7, 8])
print(type(b)) # <class 'numpy.ndarray'>
```

</td><td>

```go
import ng "github.com/goplus/numgoplus"
a = np.arange(15).reshape(3, 5)
// array([[ 0,  1,  2,  3,  4],
//        [ 5,  6,  7,  8,  9],
//        [10, 11, 12, 13, 14]])
a.shape # (3, 5)
a.ndim # 2
a.dtype.name # 'int64'
a.itemsize # 8
a.size # 15
type(a) # <class 'numpy.ndarray'>
b = np.array([6, 7, 8])
type(b)
```

</td></tr></table>
