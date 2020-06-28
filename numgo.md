# Proposal: `numgo+` and `GoTorch` Basing on Go+

Go+ simplifies Go syntax in a way that is good for data science.  To prosper the
idea and make it into a society, I propose to found new projects `numgo+` and
`gotorch` just like `numpy` and PyTorch built upon Python.

| Python-based stack | Go+-based stack |
|--------------------|-----------------|
| PyTorch            | GoTorch         |
| numpy              | numgo+          |
| Python             | Go+             |

According to my experience as a former leader of Baidu PaddlePaddle and a senior
staff data scientist at LinkedIn, I personally would prefer the Go+-based tech
stack for reasons:

- Go+ is compiled and implies higher runtime efficiency.
- Go+, like Go, is strongly and statically typed, which means less error-prone
  at runtime.
- Go+, inherits the syntax from Go, is strict, which means usually there is only
  one way to implementing an idea -- comparing to Python that you can write a
  dozens of different code snippets all implementing the same idea.  Such strict
  syntax makes codebases tolerance to a bunch of contributors who have various
  background, mindsets, and skill levels.

## `numgo+`

This document focuses on `numgo+`, which, like `numpy` provides the basic data
type for PyTorch, could be the basis of the proposed GoTorch.

At the heart of `numpy` is a data type `ndarray` that encapsulate a tensor.  I
propose to have `numgoplus.ndarray` as a counterpart which has compatible API to
ease the migration from `numpy` to `numgo+`.

### Array Creation

The following example comes from the official [numpy
tutorial](https://numpy.org/devdocs/user/quickstart.html#an-example).  The
proposed `numgo+` counterpart is to the right.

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
a := ng.arange(15).reshape(3, 5)
fmt.Println(a)
// array([[ 0,  1,  2,  3,  4],
//        [ 5,  6,  7,  8,  9],
//        [10, 11, 12, 13, 14]])
fmt.Println(a.Shape()) // (3, 5)
fmt.Println(a.Ndim())  // 2
fmt.Println(a.Dtype().Name()) // 'int64'
fmt.Println(a.Itemsize()) // 8
fmt.Println(a.Size()) // 15
fmt.Println(reflect.TypeOf(a)) // numgoplus.ndarray
b = ng.array([6, 7, 8])
fmt.Println(b)
// array([6, 7, 8])
fmt.Println(reflect.TypeOf(b)) // numgoplus.ndarray
```

</td></tr></table>


### Array Literals

In Go, we write array/slice literals with type explicitly.

```go
a := [][]float64{
	{1.0, 2.0, 3.0},
	{1.0, 2.0, 3.0}}
```

Go+ can automatically [derive the
type](https://github.com/qiniu/goplus/blob/master/tutorial/08-SliceLit/slicelit.gop)
from the element literals, thus enables a much easier way that looks like
Python.

```go
a := [[1.0, 2.0, 3.0],
      [1.0, 2.0, 3.0]]
```

This enables `numgo+` an API of literal arrays like `numpy`.


<table><tr><td>

```python
b = np.array([[1.5,2,3], [4,5,6]])
# array([[1.5, 2. , 3. ],
#        [4. , 5. , 6. ]])
```

</td><td>

```go
b := ng.array([[1.5,2,3], [4,5,6]])
// array([[1.5, 2. , 3. ],
//        [4. , 5. , 6. ]])
```

</td></tr></table>
