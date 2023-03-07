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

 ```
import "fmt"

type Shape interface {
	GetArea() float64
	GetPerimeter() float64
}

type Circle struct {
	R float64
}

func (c Circle) GetArea() float64 {
	return 3.14 * c.R * c.R
}

func (c Circle) GetPerimeter() float64 {
	return 3.14 * 2 * c.R
}

type Square struct {
	W float64
	H float64
}

func (s *Square) GetArea() float64 {
	return s.W * s.H
}

func (s *Square) GetPerimeter() float64 {
	return 2 * (s.W + s.H)
}

type Triangle struct {
	W float64
	H float64
}
```
* 如果把T类型的实例赋值给接口变量，那么将拷贝该实例的数据结构到接口变量中。
* 如果把*T类型的实例指针赋值给接口变量，那么仅拷贝指针值到接口变量中。
* 如果将一个接口变量赋值给另一个接口变量，两个接口变量将会引用同一个实例。
```
func main() {
	var s Shape
	fmt.Println(s) // 输出:  <nil>

	s = nil
	fmt.Println(s) // 输出:  <nil>

	s = Circle{10} // 等号右侧表达式的值是Circle类型，Circle类型实现了Shape接口，因此可以赋值给Shape接口变量
	fmt.Println(s) // 输出:  {10}

	s = &Circle{10} // 等号右侧表达式的值是*Circle类型，*Circle类型实现了Shape接口，因此可以赋值给Shape接口变量
	fmt.Println(s)  // 输出:  &{10}

	s = &Square{10, 10} // 等号右侧表达式的值是*Square类型，*Square类型实现了Shape接口，因此可以赋值给Shape接口变量
	fmt.Println(s)      // 输出:  &{10 10}
```
```
	// s = Square{10, 10}	//编译会报错				

	// 因为等号右侧表达式的值是Square类型，Square类型并没有实现Shape接口（尽管*Square类型实现了Shape）
```
![image](https://user-images.githubusercontent.com/114210154/223453379-53eaccc7-c03e-4a16-8194-22a9aaa2a273.png)

```
	// s = Triangle{10, 10}					// 编译错误。很明显Triangle没有实现Shape接口。

	// 接口变量可以赋值给相同类型的接口变量
	s = Circle{10}
	var s2 Shape = s
	fmt.Println(s2) // 输出：{10}
}


```

```
var s Shape
    var s2 Shape
    
    c := Circle{10}
    s = c							// 此时将复制整个Circle实例到s中，s中存放的是c的一个副本
    s2 = s							// s2与s引用的是同一个Circle实例
    c.R = 50
    fmt.Println(c)					// 输出：{50}
    fmt.Println(s)					// 输出：{10}
    fmt.Println(s2)					// 输出：{10}
    
    c = Circle{10}
    s = &c							// 此时将复制一个*Circle指针到s中，s中存放的是一个指向c的指针
    s2 = s							// s2中的指针值也会指向c
    c.R = 50
    fmt.Println(c)					// 输出：{50}
    fmt.Println(s)					// 输出：&{50}
    fmt.Println(s2)					// 输出：&{50}
```


