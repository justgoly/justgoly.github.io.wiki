# go的接口
## 接口的定义
go接口包含两种形式：一种是带方法签名的接口，一种是空接口。
带方法签名的接口内部包含其他类型可以实现的方法签名的集合。（👇都是）
### 直接定义
```
type Writer interface {
    Write(p []byte) (n int, err error)
}

type Reader interface {
	Read(p []byte) (n int, err error)
}
```
### 组合定义
```
type ReadWriter interface {
    Reader
    Writer
}
```
### 部分组合部分直接
```
type ReadWriter interface {
    Reader
    Write(p []byte) (n int, err error)
}
```
## 接口的实现
如果一个类型实现了一个接口要求的所有方法，那么这个类型实现了这个接口。

一个接口可以被多个类型实现，一个类型也可以实现多个接口。
```

// Square类型实现了接口的所有方法，因此Square实现了接口Shape；
// Triangle类型只实现了接口的一部分方法，因此Triangle未实现接口Shape。

type Shape interface {
    GetArea() float64
    GetPerimeter() float64
}

type Square struct {
    W float64
    H float64
}

// Square实现Shape接口的GetArea方法
func (s Square)GetArea() float64 {
    return s.W * s.H
}

// Square实现Shape接口的GetPerimeter方法
func (s Square)GetPerimeter() float64 {
    return 2 * (s.W + s.H)
}

type Triangle struct {
    W float64
    H float64
}

// Triangle只实现了Shape接口的GetArea方法，没有实现GetPerimeter方法，因此Triangle没有实现Shape接口。
func (t Triangle)GetArea() float64 {
    return t.W * t.H / 2
}

```
### 指针类型(*T)实现方法
```

type Square struct {
    W float64
    H float64
}

// *Square实现Shape接口的GetArea方法
func (s *Square)GetArea() float64 {
    return s.W * s.H
}

// *Square实现Shape接口的GetPerimeter方法
func (s *Square)GetPerimeter() float64 {
    return 2 * (s.W + s.H)
}

```
 

