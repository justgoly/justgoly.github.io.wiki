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
* . 实现接口的方法是，如果接收者都是* T类型，称作* T类型实现了该接口。
* . 如果方法的接收者为T类型，可以使用任意* T类型的接收者来调用，因此在Go语言中规定，如果通过T类型实现了一个接口，那么* T类型也自动实现了该接口。
* . 如果方法的接收者为* T类型，仅能通过可取地址的T类型接收者来调用，不能用不可取地址的T类型接收者（比如字面量）来调用，因此在Go语言中规定，如果通过* T类型实现了一个接口，那么T类型并没有实现该接口。

（方法与接口不同，在方法中接受者为* T和T可以相互调方法，go编译器会进行隐式转换，但参数不能）

综上所述，当你在类型T中实现一个接口时，最好采取接收者要么全都是T类型，要么全都是* T类型。如果一个接口实现时混合使用两种方式，最终导致的结果就是只有* T类型实现了该接口，T类型没有实现该接口。
## 接口的赋值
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
* 如果把T类型的实例赋值给接口变量，那么将拷贝该实例的数据结构到接口变量中。
* 如果把*T类型的实例指针赋值给接口变量，那么仅拷贝指针值到接口变量中。
* 如果将一个接口变量赋值给另一个接口变量，两个接口变量将会引用同一个实例。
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
## 接口的调用
调用类似与java的接口调用
```
var s Shape
s=Circle{100}
s.GetArea()
```
## 空接口interface{}
空接口不含任何方法，所以所有类型都实现了interface{}。
所以类型的值都可以赋给interface{}
```
        var m interface{}
	m = "justgo"
	fmt.Println(m)
```
## 接口值
从概念上来讲，一个接口类型的值（简称接口值）其实有两部分：一个具体的类型和该类型的一个值。两者称为接口的动态类型和动态值
因为go是静态类型语言，所以类型不是一个值，只是一个概念，在概念模型中用类型描述符提供每个类型的具体信息。

接口的零就是把它的动态类型和值都设置为nil。一个接口值是否是nil取决于它的动态类型，动态类型为nil，接口值为nil.
可以用w==nil或者w！=nil来检测一个接口是否为nil。调用一个nil接口的任何方法都会导致崩溃。
下面是一个nil接口值

![image](https://user-images.githubusercontent.com/114210154/223467237-afbb4a49-d8ff-4e6d-9480-d120487950b4.png)

当把一个Circle实例赋值给接口变量时，接口值发生的变化如下。

![image](https://user-images.githubusercontent.com/114210154/223469562-195599e0-a0fe-4e83-af5e-248931812829.png)

接口值的动态类型为Circle类，动态值为一个指向Circle实例的指针

如果赋值的是实例的指针，动态类型变为*Circle类，动态值不发生变化

![image](https://user-images.githubusercontent.com/114210154/223470702-916c63e6-88e8-468f-b6ab-fb27e60b5b2e.png)


一般来讲，在编译时我们无法知道一个接口值的动态类型会是什么，所以通过接口来做调用必然需要使用动态分发。即，编辑器必须生成一段代码来从类型描述符拿到对应的方法地址，再间接的调用该方法地址。调用该方法的接口者就是接口值的动态值。

接口值可以用==和!=操作符来比较。如果两个接口值都是nil或者二者的动态类型完全一致且动态值都相等，那么两个接口值相等。（因为接口值可以比较，所以可以做map的键）

在比较两个接口值时，如果两个接口值的动态类型一致，但对应的动态值是不可比较的（比如slice），那么这个比较在执行时会发生崩溃：
```
var x interface{}=[]int{1,2,3}
fmt.println(x==x)//宕机：试图比较不可比较的类型[]int
```
当处理错误或者调试时，能拿到接口值得动态类型是很有帮助的。可以使用fmt包的%T来实现这个需求：
```
var w io.Writer
fmt.Printf("%T\n", w)			// <nil>

w = os.Stdout
fmt.Printf("%T\n", w)			// *os.File

w = new(bytes.Buffer)
fmt.Printf("%T\n", w)			// *bytes.Buffer
```
**注意：含有空指针的非空接口**

nil的接口值（其中不包含任何信息）与仅仅动态值为nil的接口值是不一样的。
含有空指针的非空接口！=nil，它的动态类型不为nil
## 类型断言
类型断言是一个作用在接口值上的操作，写出来类似于x.(T)，其中x是一个接口类型的表达式，而T是一个类型（称为断言类型）。类型断言会检查接口值得动态类型是否满足指定的断言类型。
        
1. 如果断言类型T是一个具体类型，那么类型断言就会检查x的动态类型是否就是T。如果检查成功，类型断言的结果就是x的动态值，类型当然就是T。换句话说，类型断言就是用来从接口值中把动态值取出来的操作。如果检查失败，那么操作崩溃。有两个返回值，如果断言成功第一个返回值为该变量对应的数据,否则返回该类型的空值,第二个参数是一个布尔值
如果断言成功则返回的是一个true，否则返回false
2. 如果断言类型T是一个接口类型，那么类型断言检查x的动态类型是否满足T。如果检查成功，动态之并没有提取出来，结果仍然是一个接口值，接口值的类型和和值部分也没有变更，只是结果的类型为接口类型T。换句话说，类型断言是一个接口值表达式，从一个接口类型变更为拥有另外一套方法的接口类型，但保留了接口值中的动态类型和动态值部分。

--1.
```
         var w io.Writer
	 w = os.Stdout
         f := w.(*os.File)
        fmt.Printf("%T\n", f)  //*os.File
```

--2.
```
        var w io.Writer
	w = os.Stdout
	f := w.(io.ReadWriter)
	fmt.Printf("%T\n", f)  //*os.File
	fmt.Printf("%T\n", w)  //*os.File
```
f的类型为w的接口类型。

无论哪种类型作为断言类型，如果操作数是一个空接口值，类型断言都失败。


## 类型分支
判断x的类型，然后按顺序来判定哪一个case分支中的类型与其匹配。当一个分支匹配时，对应的代码会执行。
```
switch x := x.(type) {
case nil:		// ...
case int, uint:	        // ...
case bool:		// ...
case string:	        // ...
default:		// ... 
}
```
## 接口嵌套
```
type People interface {
	ReturnName() string
}

type Role interface {
	People // 接口嵌套
	ReturnRole() string
}

type Student struct {
	Name string
}

func (s Student) ReturnName() string {
	return s.Name
}

func (s Student) ReturnRole() string {
	return "学生"
}
--------------------------------------------
cbs := Student{Name: "咖啡色的羊驼"}

	var a Role
	a = cbs
	name := a.ReturnName()       //直接调用
	fmt.Println(name)           //咖啡色的羊驼

```
# 接口拓展
## 接口实现多态
多态：
多态就是指程序中定义的引用变量所指向的具体类型和通过该引用变量发出的方法调用在编程时并不确定，而是在程序运行期间才确定，即一个引用变量倒底会指向哪个类的实例对象，该引用变量发出的方法调用到底是哪个类中实现的方法，必须在由程序运行期间才能决定。因为在程序运行时才确定具体的类，这样，不用修改源程序代码，就可以让引用变量绑定到各种不同的类实现上，从而导致该引用调用的具体方法随之改变，即不修改程序代码就可以改变程序运行时所绑定的具体代码，让程序可以选择多个运行状态，这就是多态性。

可以利用接口实现多态，如下：
```
import "fmt"

type Conn interface {
	Eat()
}

type cat struct {
	name string
}

func (a cat) Eat() {
	fmt.Println(a.name, "我吃猫粮")
}

type lion struct {
	name string
}

func (a lion) Eat() {
	fmt.Println(a.name, "我吃羚羊")
}
func show(conn Conn) {     //多态函数实现
	conn.Eat()
	return
}
func main() {
	c := cat{"miao"}   //miao 我吃猫粮
	show(c)
	l := lion{"lion"}   //lion 我吃羚羊
	show(l)
}

```

**接口类型不能作为方法的接受者**
```
type I interface{}
Func (i I)k(){}

```
会将抛出一个编译期错误 `invalid receiver type I (I is an interface type)`。
