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
 