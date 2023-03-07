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

Go语言对接口实现的规定：

* . 实现接口的方法时，如果接收者都是T类型，称作T类型实现了该接口。
* . 实现接口的方法是，如果接收者都是*T类型，称作*T类型实现了该接口。
* . 如果方法的接收者为T类型，可以使用任意*T类型的接收者来调用，因此在Go语言中规定，如果通过T类型实现了一个接口，那么*T类型也自动实现了该接口。
* . 如果方法的接收者为*T类型，仅能通过可取地址的T类型接收者来调用，不能用不可取地址的T类型接收者（比如字面量）来调用，因此在Go语言中规定，如果通过*T类型实现了一个接口，那么T类型并没有实现该接口。

（方法与接口不同，在方法中接受者为*T和T可以相互调方法，go编译器会进行隐式转换，但参数不能）

综上所述，当你在类型T中实现一个接口时，最好采取接收者要么全都是T类型，要么全都是*T类型。如果一个接口实现时混合使用两种方式，最终导致的结果就是只有*T类型实现了该接口，T类型没有实现该接口。

 

